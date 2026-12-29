# TileLink协议与片上互连

> 本文围绕TileLink片上互连协议（以TileLink Specification 1.8.1为基准）梳理其核心原理，重点涵盖协议分层、五通道与无死锁设计、突发与事务追踪机制、TL-C权限树一致性模型及典型交互时序。片上网络（NoC）通用拓扑与路由原理留待后续按需补充。

## 目录

- [1. TileLink定位与三级符合性层级](#1-tilelink定位与三级符合性层级)
- [2. 五通道架构与无死锁原理](#2-五通道架构与无死锁原理)
- [3. 传输规则、关键信号与事务追踪](#3-传输规则关键信号与事务追踪)
- [4. 核心消息类型总览](#4-核心消息类型总览)
- [5. TL-C缓存一致性：权限树与状态转换](#5-tl-c缓存一致性权限树与状态转换)
- [6. 典型TL-C事务交互时序](#6-典型tl-c事务交互时序)
- [7. 关键工程边界与AXI对比](#7-关键工程边界与axi对比)

---

## 1. TileLink定位与三级符合性层级

**TileLink** 是源自UC Berkeley与SiFive的开放片上互连标准，广泛用于RISC-V处理器生态（如Rocket Chip、BOOM、香山等）。与传统仅定义读写总线的协议不同，TileLink从设计之初就将 **多级树状缓存一致性** 纳入协议本身，使处理器核、多级Cache、DMA与外设能够在统一框架下互联。

### 1.1 基本角色

TileLink链路两端严格区分两个角色：

- **Client（主设备 / Master）** ：主动发起访存或获取缓存权限请求的一方，例如CPU核、L1 Cache、DMA引擎。
- **Manager（从设备 / Slave）** ：管理特定地址空间并负责响应请求与维护一致性的一方，例如L2/LLC、内存控制器、外设控制器。
- **级联特性** ：中间级缓存（如L2 Cache）同时扮演双重角色——面对L1时它是Manager，面对L3或主存时它是Client，从而天然构成树状存储层次。

### 1.2 三个递进符合性层级

TileLink按功能复杂度划分为三个严格嵌套的层级（ $\text{TL-UL} \subset \text{TL-UH} \subset \text{TL-C}$ ），不同外设与核按需实现对应子集即可，通过标准桥接器即可互联：


| 层级      | 全称                 |   使用通道   | 核心能力                                                                                              | 典型适用场景                                |
| :---------- | :--------------------- | :-------------: | :------------------------------------------------------------------------------------------------------ | :-------------------------------------------- |
| **TL-UL** | Uncached Lightweight |     A、D     | 非缓存读写（ `Get` / `PutFullData` / `PutPartialData` ），不支持突发以外的复杂操作                    | 寄存器MMIO、低速外设、简单非一致取指        |
| **TL-UH** | Uncached Heavyweight |     A、D     | 在TL-UL基础上增加 **原子读改写** （ `ArithmeticData` / `LogicalData` ）与 **预取提示** （ `Intent` ） | DMA、加速器、需原子操作或预取的非缓存主设备 |
| **TL-C**  | Cached               | A、B、C、D、E | 在TL-UH基础上引入 **完整缓存一致性** （权限获取、探测、授权、释放）                                   | 多核L1 DCache、L2/L3一致性缓存层次          |

---

## 2. 五通道架构与无死锁原理

### 2.1 五条独立单向通道

为了将不同阶段的消息物理隔离，TileLink在TL-C中定义了 **A、B、C、D、E五条相互独立的单向通道** ，每条通道均采用标准的 `valid` / `ready` 握手流控：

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
- **C通道（Client → Manager）** ：响应B通道的探测（ `ProbeAck` / `ProbeAckData` ），或主动替换并释放缓存块（ `Release` / `ReleaseData` ）。
- **D通道（Manager → Client）** ：返回A通道的读写/授权响应（ `AccessAck` / `AccessAckData` / `Grant` / `GrantData` ），或确认C通道的主动释放（ `ReleaseAck` ）。
- **E通道（Client → Manager）** ：Client收到D通道 `Grant` 后回发最终确认（ `GrantAck` ），标志一次权限获取事务在Manager端彻底串行化完成。

### 2.2 通道优先级与协议级无死锁

在片上网络中，若多类消息共享缓冲或形成循环等待，极易发生死锁。例如：L2为处理Core 0的A通道请求，必须经B通道去Probe Core 1，Core 1必须经C通道回传数据，L2才能经D通道向Core 0发Grant，Core 0再经E通道回GrantAck释放L2槽位。

TileLink通过强制定义 **严格的通道依赖顺序与消费优先级** 从结构上消除死锁：

```text
优先级由低到高（消息因果流向，构成无环图 DAG）：

  A (请求)  --->  B (探测)  --->  C (探测响应/释放)  --->  D (响应/授权)  --->  E (授权确认)
  低优先级                                                                    高优先级
```

核心不变式为 **高优先级通道永远不得依赖或阻塞于低优先级通道** ：

1. **E通道最高** ：Manager必须能够无条件持续消费E通道的 `GrantAck` ，不依赖任何其他通道的发送空间。
2. **逐级保证前向进展** ：因为E永远可排空，D通道的 `Grant` 最终总能完成；同理C永远不被B/A阻塞，B永远不被A阻塞。
3. **无环等待（DAG）** ：任何节点内部（包括L1、Crossbar、L2）都必须保证处理高优先级通道所需缓冲与低优先级通道隔离，从而数学上杜绝跨通道协议死锁。

---

## 3. 传输规则、关键信号与事务追踪

### 3.1 握手规则、Beat与Burst

- **Valid-Ready约束** ：发送端 `valid` 不得组合依赖于接收端 `ready` （防组合环）；一旦 `valid` 拉高且未握手，该拍的控制与数据信号必须保持稳定直到 `valid && ready` 成立。
- **单拍（Beat）与突发（Burst）** ：设数据总线宽度为 $w$ 字节，单次事务访问大小为 $2^s$ 字节（ $s$ 即 `size` 字段）：
  - 当 $2^s \le w$ 时，数据在1拍（Single-Beat）内传完；
  - 当 $2^s > w$ 时，拆分为 $2^s / w$ 拍连续突发传输（Multi-Beat Burst）。
- **自然对齐与不可交织** ：TileLink要求事务地址 `address` 必须按访问大小 $2^s$ 自然对齐（低 $s$ 位为0）；且同一条通道上，一个多拍Burst一旦发出第一拍，必须连续传完所有拍， **中间不允许插入其他事务的拍** （不同通道间可自由并行交织）。

### 3.2 关键通用字段


| 信号字段             |  适用通道  | 含义与作用                                                                                       |
| :--------------------- | :----------: | :------------------------------------------------------------------------------------------------- |
| `opcode`             | A、B、C、D | 消息操作码，决定事务类型及是否携带数据负载                                                       |
| `param`              | A、B、C、D | 子操作编码：原子类型、预取提示，或TL-C权限转换码（Grow/Cap/Shrink/Report）                       |
| `size`               | A、B、C、D | 传输总字节数的以2为底对数，即实际字节数为 $2^{\text{size}}$                                      |
| `source`             | A、B、C、D | **Client端事务ID** ；Manager响应时原样回传，用于支持乱序完成与多在途事务匹配                     |
| `sink`               |    D、E    | **Manager端事务ID** ；Manager发 `Grant` 时分配，Client经E通道 `GrantAck` 回传以释放Manager跟踪槽 |
| `address`            |  A、B、C  | 自然对齐的物理目标地址                                                                           |
| `mask`               |    A、B    | 字节有效掩码，用于 `PutPartialData` 或小于总线宽度的子字访问                                     |
| `data`               | A、B、C、D | 传输数据负载（位宽为 $8w$ 比特）                                                                 |
| `denied` / `corrupt` |  A、C、D  | `denied` 表示Manager拒绝执行请求； `corrupt` 表示当前数据拍存在校验/ECC错误                      |

### 3.3 并发追踪与为什么需要E通道

TileLink **不要求不同 `source` 的请求按发送顺序返回响应** ，以充分释放乱序与并行访存吞吐：

- **Client侧追踪（ `source` ）** ：Client为每个在途请求（如MSHR项）分配唯一 `source` ；在收到该请求对应的响应前不得复用该 `source` 。
- **Manager侧串行化（ `sink` + E通道）** ：
  - 当L2向Core 0发 `GrantData` 授予某缓存块权限后，报文尚在片上网络传输中，Core 0还未真正收到。
  - 若此时Core 1立即请求同一地址，L2若马上向Core 0发B通道 `Probe` ，该 `Probe` 可能在网络中绕道超过 `GrantData` 提前抵达Core 0，导致一致性混乱。
  - 因此L2在发 `Grant` 时携带自身追踪槽编号 `sink` 并锁住该地址，直到收到Core 0发回的 `E: GrantAck(sink)` 确认权限已落袋，才释放锁与 `sink` 槽位。这就是 **E通道作为串行化终点** 的根本作用。

---

## 4. 核心消息类型总览

### 4.1 非缓存消息（TL-UL / TL-UH）


| 请求通道（A）    | 最低层级 | 响应通道（D）   | 语义说明                                                |
| :----------------- | :--------: | :---------------- | :-------------------------------------------------------- |
| `Get`            |  TL-UL  | `AccessAckData` | 读取指定地址与大小的数据                                |
| `PutFullData`    |  TL-UL  | `AccessAck`     | 全掩码写入数据（覆盖访问区间全部字节）                  |
| `PutPartialData` |  TL-UL  | `AccessAck`     | 按 `mask` 部分字节写入数据                              |
| `ArithmeticData` |  TL-UH  | `AccessAckData` | 原子算术读改写（MIN/MAX/MINU/MAXU/ADD），返回旧值       |
| `LogicalData`    |  TL-UH  | `AccessAckData` | 原子逻辑读改写（XOR/OR/AND/SWAP），返回旧值             |
| `Intent`         |  TL-UH  | `HintAck`       | 预取或提前准备缓存提示（Read/Write Intent），不返回数据 |

### 4.2 缓存一致性消息（TL-C）


| 事务类型               | 发起通道与消息    | 响应/确认路径                   | 语义说明                                                                              |
| :----------------------- | :------------------ | :-------------------------------- | :-------------------------------------------------------------------------------------- |
| **获取数据与权限**     | `A: AcquireBlock` | `D: GrantData` → `E: GrantAck` | Client缺失缓存块，请求拉取数据并提升权限（也可在无需数据时返回 `Grant` ）             |
| **仅升级权限**         | `A: AcquirePerm`  | `D: Grant` → `E: GrantAck`     | Client已有有效只读副本（Branch），仅请求升至可写权限（Tip），省去数据重传             |
| **探测数据与权限**     | `B: ProbeBlock`   | `C: ProbeAck` / `ProbeAckData`  | Manager探测某块：若Client持有脏数据则经 `ProbeAckData` 写回，否则 `ProbeAck` 仅报降权 |
| **仅探测权限**         | `B: ProbePerm`    | `C: ProbeAck` / `ProbeAckData`  | Manager用于收集/降级权限（如配合 `AcquirePerm` 消除其他只读副本）                     |
| **主动释放（干净）**   | `C: Release`      | `D: ReleaseAck`                 | Client主动驱逐干净缓存块并通知Manager降权（无需E通道）                                |
| **主动释放（脏写回）** | `C: ReleaseData`  | `D: ReleaseAck`                 | Client主动驱逐脏缓存块并写回最新数据（无需E通道）                                     |

---

## 5. TL-C缓存一致性：权限树与状态转换

### 5.1 树形权限模型（Nothing / Branch / Trunk / Tip）

与扁平总线监听常用的MESI命名不同，TileLink-C面向任意深度的多级树状缓存层次，将每个缓存节点对某数据块的权限抽象为 **树上的四种位置角色** ：


| 权限角色    | 简写 |    读/写能力    |          与MESI直观对应          | 树形语义说明                                                                             |
| :------------ | :----: | :----------------: | :--------------------------------: | :----------------------------------------------------------------------------------------- |
| **Nothing** | `N` |    无读、无写    |          Invalid (`I`)          | 本地无有效副本                                                                           |
| **Branch**  | `B` |   只读、不可写   |           Shared (`S`)           | 共享只读叶节点，允许多个副本并存，数据必干净                                             |
| **Trunk**   | `T` | 本地不可直接读写 |          （层次目录态）          | 位于通往唯一 `Tip` 的主干路径上，已将写权下放给某子缓存；需先 `Probe` 回收后才可恢复读写 |
| **Tip**     | `T` |    可读、可写    | Exclusive (`E`) / Modified (`M`) | 权限树中唯一的读写权限持有者（串行化点）；是否脏由节点本地 `dirty` 位记录                |

对任意一个缓存块地址，全局缓存树在稳定态下满足 **全局单写或多读不变式** ，合法形态可直观表示为：

```text
  形态一：多核共享只读（Tip 停留在 L2）         形态二：单核独占可写（Tip 下放到 Core 0）

              [ Memory ]                                    [ Memory ]
                  |                                             |
              [ L2: Tip ]                                  [ L2: Trunk ]
               /       \                                     /       \
     [Core0: Branch] [Core1: Branch]                [Core0: Tip]  [Core1: Nothing]
      (只读, 干净)     (只读, 干净)                 (可读可写/可脏)     (无效)
```

该模型的优雅之处在于 **递归自相似** ：无论系统是2级缓存还是3级多簇缓存，每对相邻父子接口都只需遵守同一套TL-C消息协议，无需关心更上层或更下层的具体实现。

### 5.2 四类权限转换参数（ `param` ）

TL-C在消息 `param` 字段中显式编码权限变化，共四类（协议线上传输用 `N` / `B` / `T` 表示权限等级）：


| 类别                       | 使用消息                                                | 可选编码                   | 含义                                                                                            |
| :--------------------------- | :-------------------------------------------------------- | :--------------------------- | :------------------------------------------------------------------------------------------------ |
| **Grow（升权请求）**       | `AcquireBlock` / `AcquirePerm`                          | `NtoB` 、 `NtoT` 、 `BtoT` | Client向Manager声明“我当前是什么权限，想升到什么权限”                                         |
| **Cap（上限/授权目标）**   | `ProbeBlock` / `ProbePerm` / `Grant` / `GrantData`      | `toT` 、 `toB` 、 `toN`    | Manager指令：在 `Probe` 中表示降权后 **最高允许保留** 的权限；在 `Grant` 中表示授予Client的权限 |
| **Shrink / Prune（降权）** | `Release` / `ReleaseData` / `ProbeAck` / `ProbeAckData` | `TtoB` 、 `TtoN` 、 `BtoN` | Client回报已将权限从高位降至低位（若原持脏数据则必须用 `*Data` 写回）                           |
| **Report（维持汇报）**     | `ProbeAck` / `ProbeAckData` / `Release`                 | `TtoT` 、 `BtoB` 、 `NtoN` | Client权限未变化（例如被 `Probe(toB)` 时本地原本已是 `B` 或 `N` ），仅做状态汇报                |

---

## 6. 典型TL-C事务交互时序

### 6.1 场景一：写缺失触发跨核Probe与完整五通道握手

假设某缓存块原本被Core 1独占并写脏（ `Core 1 = Tip(dirty)` ， `L2 = Trunk` ， `Core 0 = Nothing` ）。此时Core 0发生写缺失，需获取该块的独占写权限：

```text
  Core 0 (Client)                L2 / Directory (Manager)               Core 1 (Client)
    [Nothing]                           [Trunk]                          [Tip, dirty]
        |                                  |                                  |
        |--- A: AcquireBlock(NtoT, src) -->|                                  |
        |                                  | (分配MSHR, 查目录知Core1持T)      |
        |                                  |--- B: ProbeBlock(toN) ---------->|
        |                                  |                                  | (查本地Tag命中脏块,
        |                                  |                                  |  状态置为 Nothing)
        |                                  |<-- C: ProbeAckData(TtoN, data) --|
        |                                  | (更新L2数据/目录, 分配sink)       |
        |<-- D: GrantData(toT, data, sink)-|                                  |
   (写入L1, 置为Tip)                        |                                  |
        |--- E: GrantAck(sink) ----------->|                                  |
        |                                  | (释放MSHR, 事务串行化完成)         |
     [Tip]                              [Trunk]                            [Nothing]
```

*注：若Core 0原本已持有只读副本（ `Branch` ），且Core 1也持有 `Branch` ，则Core 0只需发 `A: AcquirePerm(BtoT)` ；L2向Core 1发 `B: ProbePerm(toN)` 令其失效并收到 `C: ProbeAck(BtoN)` 后，向Core 0返回不含数据的 `D: Grant(toT, sink)` ，最后Core 0回 `E: GrantAck(sink)` 即可，全程零数据块搬运。*

### 6.2 场景二：缓存容量替换与主动释放（Release）

当Core 0的L1缓存集合满，需要驱逐一个脏块（ `Tip(dirty)` ）腾出槽位时，由Client在C通道主动发起释放，整个过程只需 **C、D两通道** ：

```text
  Core 0 (Client)                L2 / Directory (Manager)
   [Tip, dirty]                         [Trunk]
        |                                  |
   (本地置为Nothing)                        |
        |--- C: ReleaseData(TtoN, data) -->|
        |                                  | (写入L2, 目录收回Core0权限,
        |                                  |  L2状态恢复为Tip)
        |<-- D: ReleaseAck(src) -----------|
   (释放本地写回缓冲)                       |
    [Nothing]                            [Tip]
```

**为什么主动释放不需要E通道？** 因为Client在发出 `Release` / `ReleaseData` 时就已经主动放弃本地权限，不存在“Manager授予新权限后担心后续Probe超车”的竞态；收到 `ReleaseAck` 即代表写回与降权已在Manager端全局可见，Client可直接释放本地追踪表项。

---

## 7. 关键工程边界与AXI对比

### 7.1 典型并发竞态：Release撞上Probe

在异步并发系统中，经常出现如下边界场景：Core 0刚把某块的 `ReleaseData` 放入C通道发出（尚未收到 `ReleaseAck` ），同时L2因Core 1的请求在B通道向Core 0发来了同一地址的 `ProbeBlock` 。

TileLink的通道优先级与状态机规则使这一竞态可以干净收口：

- **Manager侧视角** ：由于通道优先级 $C > B$ 且两消息发往相反方向，L2会在发出 `Probe` 后先收到Core 0的 `ReleaseData` 。L2须等待对应 `Probe` 的 `ProbeAck` 返回（或在协议允许范围内按规则分别响应 `ReleaseAck` ），不得混淆主动 `Release` 与被动 `ProbeAck` 。
- **Client侧视角** ：Core 0本地已将该块转为 `Nothing` 且正在等 `ReleaseAck` ；此时收到 `ProbeBlock` ，只需回传不含数据的 `C: ProbeAck(NtoN)` 告知“本地已无权限与数据”，同时继续等待原先的 `D: ReleaseAck` 完成释放流程。

### 7.2 TileLink与AXI4 / ACE简明对比


| 对比维度            | TileLink（TL-UL / UH / C）                     | AXI4 / ACE                                                               |
| :-------------------- | :----------------------------------------------- | :------------------------------------------------------------------------- |
| **协议开放性**      | 开放免费标准，RISC-V开源核首选                 | ARM AMBA工业标准，商用IP生态最广                                         |
| **读写与通道划分**  | 请求复用A通道、响应复用D通道；TL-C用A~E共5通道 | AXI4读写地址/数据/响应分离（AW/W/B/AR/R共5通道）；ACE另增AC/CR/CD共8通道 |
| **缓存一致性**      | TL-C原生内建树状权限一致性，天然支持多级级联   | AXI4不含一致性；需升级至ACE或CHI协议                                     |
| **地址对齐与Burst** | 强约束2的幂次大小与自然对齐，控制逻辑更精简    | 支持非对齐访问、INCR/WRAP/FIXED多种Burst，灵活性更高但译码更复杂         |
| **典型无死锁手段**  | 协议强制定义 $E > D > C > B > A$ 单向优先级DAG | 依赖虚拟通道/严格ID保序规则与互连拓扑约束                                |
