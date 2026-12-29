# TileLink协议原理

> 本文基于 **TileLink Specification 1.8.1** 梳理片上互连协议的核心原理，按 **“协议定位与架构基石 → 传输机制与消息语义 → TL-C权限树一致性模型 → 典型事务、竞态与AXI对比”** 四章递进展开，聚焦“核心问题 → 机制与状态转换 → 工程边界”。片上网络（NoC）通用拓扑与路由原理留待后续按需补充。

## 目录

- [1. TileLink定位、角色与五通道无死锁架构](#1-tilelink定位角色与五通道无死锁架构)
- [2. 传输规则、信号字段与消息体系](#2-传输规则信号字段与消息体系)
- [3. TL-C缓存一致性：权限树与状态转换](#3-tl-c缓存一致性权限树与状态转换)
- [4. 典型TL-C交互时序、并发竞态与AXI对比](#4-典型tl-c交互时序并发竞态与axi对比)

---

## 1. TileLink定位、角色与五通道无死锁架构

### 1.1 协议定位、角色与三级符合性层级

**TileLink** 是源自UC Berkeley与SiFive的开放片上互连标准，广泛用于RISC-V处理器生态（如Rocket Chip、BOOM、香山等）。与传统先做非一致读写总线、再外挂一致性扩展的思路不同，TileLink从设计之初就将 **多级树状缓存一致性** 纳入协议本身，使处理器核、多级Cache、DMA与外设能够在统一框架下互联。

**链路角色与树状级联** ：TileLink接口严格区分两类节点：

- **Client（主设备 / Master）** ：主动发起访存或缓存权限请求的一方，例如CPU核、L1 Cache、DMA引擎。
- **Manager（从设备 / Slave）** ：管理特定物理地址区间、负责响应请求并维护该区间一致性的节点，例如L2/LLC、内存控制器、外设控制器。
- **级联双重角色** ：中间级缓存（如L2 Cache）向上游L1表现为Manager，向下游L3或主存表现为Client。同一套接口逐级堆叠即可组成任意深度的树状存储层次，无需为每一层另起协议。

**三个递进符合性层级（ $\text{TL-UL} \subset \text{TL-UH} \subset \text{TL-C}$ ）** ：为了既不让简单外设背负一致性硬件代价，又能与高性能核无缝互联，TileLink按能力严格嵌套为三个子集，不同层级节点通过标准协议适配器（如 `TLFragmenter` / `TLWidthWidget` ）即可桥接：

| 层级            | 全称                 |   使用通道   | 核心能力                                                                                                                                       | 典型适用场景                                |
| :-------------- | :------------------- | :-----------: | :--------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------ |
| **TL-UL** | Uncached Lightweight |     A、D     | 非缓存单拍读写（ `Get` / `PutFullData` / `PutPartialData` ），不支持多拍Burst                                                            | 寄存器MMIO、低速外设、简单非一致取指        |
| **TL-UH** | Uncached Heavyweight |     A、D     | 在TL-UL基础上增加 **多拍Burst** 、 **原子读改写** （ `ArithmeticData` / `LogicalData` ）与 **预取提示** （ `Intent` ） | DMA、加速器、需突发读写或原子的非缓存主设备 |
| **TL-C**  | Cached               | A、B、C、D、E | 在TL-UH基础上引入 **完整缓存一致性** （权限获取、探测、授权、主动释放）                                                                  | 多核L1 DCache、L2/L3一致性缓存层次          |

### 1.2 五条独立单向通道

为了把不同因果阶段的报文在物理缓冲上彻底隔离，TileLink在TL-C中定义了 **A、B、C、D、E五条相互独立的单向通道** ，每条通道均采用标准 `valid` / `ready` 握手流控：

```text
+-------------------+                                    +-------------------+
|                   | --- A: Request (Get/Put/Acquire) ->|                   |
|                   | <-- B: Probe   (ProbeBlock/Perm) --|                   |
|   Client / Master | --- C: Release / ProbeAck -------->|  Manager / Slave  |
|   (e.g. L1 Cache) | <-- D: Response / Grant / RelAck --|  (e.g. L2 / LLC)  |
|                   | --- E: GrantAck ------------------>|                   |
+-------------------+                                    +-------------------+
```

各通道核心职责如下：

- **A通道（Client → Manager）** ：发起普通读写、原子操作、预取提示，或发起缓存权限获取（ `AcquireBlock` / `AcquirePerm` ）。
- **B通道（Manager → Client）** ：Manager向持有缓存副本的Client发送探测请求（ `ProbeBlock` / `ProbePerm` ），要求其降权或交出脏数据。
- **C通道（Client → Manager）** ：响应B通道的探测（ `ProbeAck` / `ProbeAckData` ），或Client因缓存替换主动释放块（ `Release` / `ReleaseData` ）。
- **D通道（Manager → Client）** ：返回A通道的读写/授权响应（ `AccessAck` / `AccessAckData` / `Grant` / `GrantData` ），或确认C通道的主动释放（ `ReleaseAck` ）。
- **E通道（Client → Manager）** ：Client收到D通道 `Grant` / `GrantData` 后回发最终确认（ `GrantAck` ），标志一次权限获取事务在Manager端彻底串行化完成。

### 1.3 通道优先级与协议级无死锁原理

**为什么必须拆成5条通道？** 考虑多核一次典型写缺失的因果链：Core 0在A通道发请求 → L2必须经B通道去Probe Core 1 → Core 1必须经C通道回传 `ProbeAckData` → L2才能经D通道给Core 0发 `GrantData` → Core 0再经E通道回 `GrantAck` 释放L2资源。如果这些报文共享同一个物理缓冲队列，满载的A通道新请求就会堵死C/D/E的回包路径，引发经典的 **请求-响应循环等待死锁** 。

TileLink通过强制定义 **严格的通道依赖顺序与消费优先级** ，将跨通道依赖约束为一张 **有向无环图（DAG）** ：

```text
  Priority Low -> High (Acyclic Causal Dependency DAG):

  A (Request) ---> B (Probe) ---> C (ProbeAck/Rel) ---> D (Grant/Ack) ---> E (GrantAck)
  Lowest                                                                   Highest
```

协议级无死锁的核心不变式是：**高优先级通道永远不得阻塞于低优先级通道的消费进度** ：

1. **E通道最高且必可排空** ：Manager必须能够无条件持续消费E通道的 `GrantAck` ，其消费逻辑不得依赖A/B/C/D任何通道的发送空位；
2. **D通道总能前向推进** ：因为Client收到D通道 `Grant` 后只需向最高优先级的E通道发单拍 `GrantAck` ，D通道不会永久反压；
3. **逐级推导至A通道** ：同理，C通道的 `ProbeAck` / `Release` 最多等待D通道的 `ReleaseAck` 而不依赖B/A，B通道的 `Probe` 仅依赖C通道回包而不依赖A。只要每个节点（L1、Crossbar、L2）内部为五条通道维护独立缓冲，就能从数学上杜绝跨通道协议死锁。

---

## 2. 传输规则、信号字段与消息体系

### 2.1 握手规则、Beat与Burst及顺序语义

- **Valid-Ready防组合环规则** ：发送端 `valid` 绝不得组合依赖于接收端 `ready` （避免互连两端形成组合逻辑死环）；一旦 `valid` 拉高且该拍未握手，本拍所有控制与数据信号必须保持稳定直到 `valid && ready` 成立。
- **单拍（Beat）与突发（Burst）** ：设链路数据宽度为 $w$ 字节，单次事务访问总大小为 $2^s$ 字节（ $s$ 即 `size` 字段）：
  - 当 $2^s \le w$ 时，数据在1拍（Single-Beat）内传完；
  - 当 $2^s > w$ 时，拆分为 $2^s / w$ 拍连续突发传输（Multi-Beat Burst，仅TL-UH/TL-C支持）；无论是否出现错误，突发消息一旦发出都必须传完约定的全部拍数。
- **自然对齐与同通道不可交织** ：TileLink强制要求目标地址 `address` 按传输大小 $2^s$ **自然对齐** （低 $s$ 位为0），大幅精简Crossbar与Cache的拆分拼接逻辑。同一条通道上，一个多拍Burst一旦送出第一拍，必须连续送完其余各拍，**中间不允许插入其他事务的拍** （不同通道间可自由并行交织）。
- **顺序与乱序语义** ：
  - **不同 `source` 间允许乱序** ：Manager可根据DRAM/L2命中快慢乱序返回不同 `source` 的D通道响应，充分释放存储级并行（MLP）；
  - **同一 `source` 内通常串行不重用** ：Client在收到某 `source` 对应的完整响应前不得复用该 `source` 编号（不同 `source` 对同一地址的并发请求由Client自身顺序约束或Manager串行化）。

### 2.2 关键通用字段与错误语义

| 信号字段    |  适用通道  | 含义与作用                                                                                                                     |
| :---------- | :--------: | :----------------------------------------------------------------------------------------------------------------------------- |
| `opcode`  | A、B、C、D | 消息操作码，决定事务语义及该消息是否携带数据负载                                                                               |
| `param`   | A、B、C、D | 子操作编码：原子操作类型、预取提示，或TL-C权限转换码（Grow/Cap/Shrink/Report）                                                 |
| `size`    | A、B、C、D | 传输总字节数的以2为底对数，实际字节数为 $2^{\text{size}}$                                                                    |
| `source`  | A、B、C、D | **Client端事务ID** ；Manager响应时原样回传，用于匹配多在途乱序响应（对应L1 MSHR槽号）                                    |
| `sink`    |    D、E    | **Manager端事务ID** ；Manager发 `Grant` 时分配，Client经E通道 `GrantAck` 回传以释放Manager追踪槽                     |
| `address` |  A、B、C  | 按 $2^{\text{size}}$ 自然对齐的物理目标地址                                                                                  |
| `mask`    |    A、B    | 字节有效掩码（位宽 $w$ 比特），用于 `PutPartialData` 或子字访存                                                            |
| `data`    | A、B、C、D | 传输数据负载（位宽 $8w$ 比特）                                                                                               |
| `denied`  |     D     | 1-bit访问拒绝标志（如触发PMP/防火墙违例），置1时该操作未产生副作用且不改变状态/权限                                            |
| `corrupt` | A、B、C、D | 逐拍（per-Beat）数据损坏标志（如不可纠正ECC错误）；当D通道 `denied == 1` 且带数据时，协议要求对应数据拍也置 `corrupt == 1` |

### 2.3 并发追踪机制与为什么需要E通道

在多核乱序系统中，仅靠A/D两通道和Client的 `source` 足以追踪普通非缓存读写，但在 **TL-C缓存权限转移** 中却远远不够—— **E通道与 `sink` 字段的核心职责是充当Manager侧的权限串行化终点** 。

考虑没有E通道时会发生的 **Probe超车竞态** ：

1. Core 0向L2请求某块权限，L2处理完后经D通道发回 `GrantData` ；但此时报文还在片上网络中传输，尚未抵达Core 0；
2. 紧接着下一拍Core 1也请求同一地址，若L2以为Core 0已经拿到权限、立刻经B通道向Core 0发 `ProbeBlock` ；
3. 由于B与D是两条独立通道且可能走不同路由， `ProbeBlock` 极易 **超过 `GrantData` 提前抵达Core 0** ——此时Core 0根本还没拿到该块，要么误回 `Nothing` 导致后续收到 `GrantData` 后偷偷留下一份幽灵副本，要么状态机直接错乱。

**TileLink的解法（ `sink` + E通道锁定）** ：

1. L2发出 `D: Grant / GrantData` 时，为该笔事务分配自身追踪槽号 `sink` 并 **锁定该地址的目录槽** （暂缓向该核发送针对此地址的新 `Probe` ）；
2. Core 0真正收到 `Grant / GrantData` 并将数据与权限写入本地L1后，向E通道回发单拍 `E: GrantAck(sink)` ；
3. L2收到 `GrantAck(sink)` 后，确认权限已在Core 0端彻底落袋，这才释放该 `sink` 槽位与地址锁，允许后续请求继续推进。

### 2.4 核心消息类型总览

**非缓存消息（TL-UL / TL-UH，仅用A、D通道）** ：

| 请求通道（A）      | 最低层级 | 响应通道（D）     | 语义说明                                                |
| :----------------- | :------: | :---------------- | :------------------------------------------------------ |
| `Get`            |  TL-UL  | `AccessAckData` | 读取指定地址与大小的数据（TL-UL限单拍，TL-UH支持Burst） |
| `PutFullData`    |  TL-UL  | `AccessAck`     | 全掩码写入数据（覆盖访问区间全部字节）                  |
| `PutPartialData` |  TL-UL  | `AccessAck`     | 按 `mask` 部分字节写入数据                            |
| `ArithmeticData` |  TL-UH  | `AccessAckData` | 原子算术读改写（MIN/MAX/MINU/MAXU/ADD），返回原旧值     |
| `LogicalData`    |  TL-UH  | `AccessAckData` | 原子逻辑读改写（XOR/OR/AND/SWAP），返回原旧值           |
| `Intent`         |  TL-UH  | `HintAck`       | 预取或提前准备缓存提示（Read/Write Intent），不返回数据 |

**缓存一致性消息（TL-C，使用A~E五通道）** ：

| 事务类型                     | 发起通道与消息      | 响应与确认路径                      | 语义说明                                                                                    |
| :--------------------------- | :------------------ | :---------------------------------- | :------------------------------------------------------------------------------------------ |
| **获取数据与权限**     | `A: AcquireBlock` | `D: GrantData` → `E: GrantAck` | Client缺失缓存块，请求拉取数据并提升权限（若只需升级权限也可返回 `Grant` ）               |
| **仅获取写权限**       | `A: AcquirePerm`  | `D: Grant` → `E: GrantAck`     | Client已有只读副本（或准备整行覆盖写），仅请求升至可写权限，省去数据块传输                  |
| **探测数据与权限**     | `B: ProbeBlock`   | `C: ProbeAck` / `ProbeAckData`  | Manager探测某块：若Client持有脏数据必须经 `ProbeAckData` 写回，否则 `ProbeAck` 仅报降权 |
| **仅探测权限**         | `B: ProbePerm`    | `C: ProbeAck` / `ProbeAckData`  | Manager用于降级/回收权限（如配合他核 `AcquirePerm` 失效只读副本；若持有脏块仍须写回）     |
| **主动释放（干净）**   | `C: Release`      | `D: ReleaseAck`                   | Client容量替换驱逐干净块并通知Manager降权（无需E通道）                                      |
| **主动释放（脏写回）** | `C: ReleaseData`  | `D: ReleaseAck`                   | Client容量替换驱逐脏块并写回最新数据（无需E通道）                                           |

---

## 3. TL-C缓存一致性：权限树与状态转换

### 3.1 树形权限模型（Nothing / Branch / Trunk / Tip）

传统扁平总线监听常用MESI四态命名，但当缓存层次扩展到“私有L1 → 私有/簇内L2 → 共享L3 → 主存”多级树状结构时，单层MESI难以直接表达“父缓存把写权限借给了某个子缓存”的中间态。TileLink-C将每个节点对某数据块的权限抽象为 **缓存树上的四种角色** ：

| 权限角色          | 线上传输简称 |  本地读/写能力  |            与MESI直观对应            | 树形语义说明                                                                                     |
| :---------------- | :----------: | :--------------: | :----------------------------------: | :----------------------------------------------------------------------------------------------- |
| **Nothing** |    `N`    |    无读、无写    |           Invalid (`I`)           | 本地无有效副本                                                                                   |
| **Branch**  |    `B`    |   只读、不可写   |            Shared (`S`)            | 共享只读叶节点，允许多个副本并存，数据必干净                                                     |
| **Trunk**   |    `T`    | 本地不可直接读写 |          （父级目录中继态）          | 位于通往唯一 `Tip` 的主干路径上，已将写权下放给某子缓存；需先 `Probe` 回收写权后才可恢复读写 |
| **Tip**     |    `T`    |    可读、可写    | Exclusive (`E`) / Modified (`M`) | 权限树中唯一的读写权限持有者（串行化点）；数据是否脏由节点本地 `dirty` 位记录                  |

**全局不变式与递归自相似** ：对任意一个缓存块地址，全局缓存树在稳定态下永远满足 **“全局唯一Tip（单写者），或仅由Tip及其下属多个Branch组成（多读者）”** 。更关键的是，相邻父子接口之间只需暴露 `N / B / T` 三档权限（父节点只需把写权交给子节点，自身即从 `Tip` 变为 `Trunk` ），使得2级、3级乃至多簇缓存全部复用完全一致的协议状态机：

```text
  Case 1: Multi-Core Shared Read-Only           Case 2: Single-Core Exclusive Write
  (Tip stays at L2)                             (Tip delegated to Core 0)

              [ Memory ]                                    [ Memory ]
                  |                                             |
              [ L2: Tip ]                                  [ L2: Trunk ]
               /       \                                     /       \
     [Core0: Branch] [Core1: Branch]                [Core0: Tip]  [Core1: Nothing]
      (RO, Clean)     (RO, Clean)                    (RW, Dirty)     (Invalid)
```

### 3.2 四类权限转换参数（ `param` ）

TL-C在各通道消息的 `param` 字段中显式编码权限跃迁方向，共四类（线上传输统一使用 `N` / `B` / `T` 标识权限等级）：

| 类别                             | 使用消息                                                        | 可选编码                         | 含义与作用                                                                                                |
| :------------------------------- | :-------------------------------------------------------------- | :------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| **Grow（升权请求）**       | `AcquireBlock` / `AcquirePerm`                              | `NtoB` 、 `NtoT` 、 `BtoT` | Client向Manager声明“本地当前权限 → 期望升至的目标权限”                                                 |
| **Cap（上限/授权目标）**   | `ProbeBlock` / `ProbePerm` / `Grant` / `GrantData`      | `toT` 、 `toB` 、 `toN`    | Manager指令：在 `Probe` 中限定降权后 **最高允许保留** 的权限；在 `Grant` 中表示授予Client的权限 |
| **Shrink / Prune（降权）** | `Release` / `ReleaseData` / `ProbeAck` / `ProbeAckData` | `TtoB` 、 `TtoN` 、 `BtoN` | Client回报已将本地权限从高位降至低位（若原持脏数据则必须用 `*Data` 写回）                               |
| **Report（维持汇报）**     | `ProbeAck` / `ProbeAckData` / `Release`                   | `TtoT` 、 `BtoB` 、 `NtoN` | Client权限未下降（例如被 `Probe(toB)` 时本地原本已是 `B` 或 `N` ），仅做状态汇报                    |

**设计细节：为什么升权请求同时声明源权限与目标权限（如 `BtoT` ）？** 当Client已有只读副本并请求 `BtoT` 升权时，如果途中恰好被其他核的 `Probe(toN)` 抢先失效，Manager收到 `AcquireBlock(BtoT)` 后即可察觉Client已不再持有有效数据，自动改为返回携带最新数据的 `GrantData(toT)` 而非空壳 `Grant(toT)` ；而 `AcquirePerm` 因为仅要权限、不需要数据（常见于已确认不会丢失或整行覆盖写的场景），Manager只需返回 `Grant(toT)` 即可。

---

## 4. 典型TL-C交互时序、并发竞态与AXI对比

### 4.1 场景一：写缺失触发跨核Probe与完整五通道握手

假设某缓存块原本被Core 1独占并写脏（ `Core 1 = Tip(dirty)` ， `L2 = Trunk` ， `Core 0 = Nothing` ）。此时Core 0发生写缺失，需拉取最新数据并获取独占写权限：

```text
  Core 0 (Client)                L2 / Directory (Manager)               Core 1 (Client)
    [Nothing]                           [Trunk]                          [Tip, dirty]
        |                                  |                                  |
        |--- A: AcquireBlock(NtoT, src) -->|                                  |
        |                                  | (Alloc MSHR; Dir: Core1=T)       |
        |                                  |--- B: ProbeBlock(toN) ---------->|
        |                                  |                                  | (Tag hit dirty;
        |                                  |                                  |  set -> Nothing)
        |                                  |<-- C: ProbeAckData(TtoN, data) --|
        |                                  | (Update L2 & Dir; alloc sink)    |
        |<-- D: GrantData(toT, data, sink)-|                                  |
  (Fill L1 -> Tip)                         |                                  |
        |--- E: GrantAck(sink) ----------->|                                  |
        |                                  | (Free MSHR & sink; serialized)   |
     [Tip]                              [Trunk]                            [Nothing]
```

> **仅升级权限变体（零数据搬运）** ：若Core 0与Core 1原本均持有只读副本（ `Branch` ），Core 0只需发 `A: AcquirePerm(BtoT)` ；L2向Core 1发 `B: ProbePerm(toN)` 令其失效并收回 `C: ProbeAck(BtoN)` 后，向Core 0返回不含数据的 `D: Grant(toT, sink)` ，最后Core 0回 `E: GrantAck(sink)` 即可，避免无谓的64B数据搬运。

### 4.2 场景二：缓存容量替换与主动释放（Release）

当Core 0的L1缓存集合满，需要驱逐一个脏块（ `Tip(dirty)` ）腾出槽位时，由Client在C通道主动发起释放，整个过程只需 **C、D两通道** ：

```text
  Core 0 (Client)                L2 / Directory (Manager)
   [Tip, dirty]                         [Trunk]
        |                                  |
  (Set -> Nothing; dirty line -> WBB)      |
        |--- C: ReleaseData(TtoN, data) -->|
        |                                  | (Write L2; revoke Core0 in Dir;
        |                                  |  L2 state -> Tip)
        |<-- D: ReleaseAck(src) -----------|
  (Free Writeback Buffer entry)            |
    [Nothing]                            [Tip]
```

**为什么主动释放不需要E通道？** 因为Client在发出 `Release` / `ReleaseData` 之前就已经主动放弃本地权限，不存在“Manager刚授予新权限、后续Probe抢跑超车”的风险；收到 `D: ReleaseAck` 即表明写回与降权已在Manager端全局可见，Client可直接释放本地Writeback Buffer追踪项。

### 4.3 典型并发竞态：Release撞上Probe与Acquire撞上Probe

在多核异步互连中，同一缓存块上的并发竞态是验证与RTL实现最容易踩坑的地方。TileLink借助通道优先级与显式串行化规则将两类高频竞态干净收口：

- **竞态一：主动 `Release` 撞上外部 `Probe`**
  - **场景** ：Core 0刚因替换把某块的 `C: ReleaseData(TtoN)` 发出（尚未收到 `D: ReleaseAck` ），同时L2因Core 1请求在B通道向Core 0发来了同一地址的 `B: ProbeBlock(toN)` 。两条消息在网络中迎面擦肩。
  - **协议解决规则（防错序、防死锁）** ：
    - **Manager侧（L2）** ：由于 `ReleaseData` 已在C通道上送出，L2先收到 `ReleaseData` ，照常接收脏数据、更新目录并经更高优先级的D通道回发 `D: ReleaseAck` （不可因正在等 `ProbeAck` 而阻塞消费C通道的 `ReleaseData` ，否则违反 $D > C > B$ 无死锁不变式）。
    - **Client侧（Core 0）** ：按照TileLink 1.8.1的在途事务约束，Core 0在发出的 `Release` 尚未收到 `D: ReleaseAck` 之前，**不得针对同一块发送 `ProbeAck`** ——必须先等待高优先级D通道的 `ReleaseAck` 抵达、确认主动释放彻底完成后，再针对刚才暂存的 `ProbeBlock` 回复不含数据的 `C: ProbeAck(NtoN)` 告知“本地已无权限与数据”，从而保证L2端状态清晰收口且绝不死锁。
- **竞态二：在途 `Acquire` 撞上外部 `Probe`**
  - **场景** ：Core 0的L1 MSHR针对地址X发出了 `A: AcquireBlock(BtoT)` （本地原本持 `Branch` ），在收到 `D: Grant` 之前，先收到了L2因Core 1更早到达而发来的 `B: ProbeBlock(toN)` 。
  - **协议解决规则** ：因为 $B > A$ 且 `Probe` 属于更早被L2串行化的请求，Core 0必须 **优先响应 `Probe`** ——把本地 `Branch` 降为 `Nothing` 并回发 `C: ProbeAck(BtoN)` ；不得因为MSHR正在等 `Grant` 而阻塞B通道，否则必然死锁。随后L2处理Core 0排在后面的 `AcquireBlock` 时，会因已知Core 0已被降权而通过 `GrantData(toT)` 补发最新数据。

### 4.4 TileLink与AXI4 / ACE简明对比

| 对比维度                  | TileLink（TL-UL / UH / C）                       | AXI4 / ACE                                                               |
| :------------------------ | :----------------------------------------------- | :----------------------------------------------------------------------- |
| **协议开放性**      | 开放免费标准，RISC-V开源核生态首选               | ARM AMBA工业标准，商用SoC与IP生态最广                                    |
| **读写与通道划分**  | 请求复用A通道、响应复用D通道；TL-C用A~E共5通道   | AXI4读写地址/数据/响应分离（AW/W/B/AR/R共5通道）；ACE另增AC/CR/CD共8通道 |
| **缓存一致性**      | TL-C原生内建树状权限一致性，天然支持多级级联     | AXI4不含一致性；需升级至ACE（监听）或CHI（分组网状一致性）               |
| **地址对齐与Burst** | 强约束 $2^s$ 大小与自然对齐，控制逻辑更精简    | 支持非对齐访问、INCR/WRAP/FIXED多种Burst，灵活性更高但译码更复杂         |
| **典型无死锁手段**  | 协议强制定义 $E > D > C > B > A$ 单向优先级DAG | 依赖同ID严格保序规则、虚拟通道与互连拓扑约束                             |
