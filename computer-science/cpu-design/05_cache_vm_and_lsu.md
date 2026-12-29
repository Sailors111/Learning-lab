# Cache微架构、虚拟内存与访存引擎

> 本文梳理处理器存储层次与核内访存子系统的核心理论，按 **“Cache基础原理 → 虚拟内存与VIPT协同 → 高性能与多级Cache → 乱序访存引擎（LSU）”** 四层递进展开，聚焦“核心瓶颈 → 硬件结构与工作机制 → 设计权衡与边界坑点”。

## 目录

- [1. Cache基础原理](#1-cache基础原理)
- [2. 虚拟内存、TLB与VIPT协同](#2-虚拟内存tlb与vipt协同)
- [3. 高性能与多级Cache微架构](#3-高性能与多级cache微架构)
- [4. 乱序访存引擎（LSU）与端到端访存流水](#4-乱序访存引擎lsu与端到端访存流水)

---

## 1. Cache基础原理

### 1.1 存储层次、局部性原理与AMAT

CPU运算速度远高于主存（DRAM）访问速度，形成经典的“存储墙（Memory Wall）”。Cache之所以能够用极小容量拦截绝大多数访存，依赖程序的两大统计规律：

- **时间局部性（Temporal Locality）** ：刚被访问过的数据或指令，短期内很可能被再次访问（如循环体指令、栈顶变量）。
- **空间局部性（Spatial Locality）** ：某地址被访问后，其邻近地址短期内很可能被访问（如顺序取指、数组遍历），因此Cache以 **缓存行（Cache Line，常见64B）** 为单位整体搬运。

Cache系统的综合访问延迟常由 **平均访存时间（AMAT）** 量化：

$$
\text{AMAT} = T_{\text{hit}} + R_{\text{miss}} \times T_{\text{penalty}}
$$

在多级缓存中，L1的缺失惩罚 $T_{\text{penalty}}$ 即等于L2的AMAT，逐级递归展开。所有Cache微架构优化本质上都是在 **命中时间** 、 **缺失率** 与 **缺失惩罚** 三者之间权衡（例如提高相联度可降缺失率，但会增加命中时间与功耗）。需要注意，在支持乱序执行与非阻塞Cache的现代核中，多笔缺失可彼此重叠（MLP），AMAT更多作为直觉指标，实际CPI惩罚会低于原始AMAT。

### 1.2 地址切分、组相联组织与读命中流程

对于总容量为 $C$ 、缓存行大小为 $B = 2^b$ 字节、组数为 $S = 2^s$ 组、相联度（路数）为 $W$ 的组相联Cache，满足容量关系 $C = S \times W \times B$ 。设物理地址位宽为 $A$ ，地址按位切分为三段，其中 Tag 位宽为 $A - s - b$ ：

```text
  MSB                                                           LSB
 +-----------------------------+------------------+----------------+
 |     Tag (A - s - b bits)    |  Index (s bits)  | Offset (b bits)|
 +-----------------------------+------------------+----------------+
        Match Target Line        Select Set(0..S-1)  Byte in Line
```

> **算例** ：40位物理地址下的 32KB、8-Way、64B行 Cache， $b = 6$ （ $2^6 = 64$ ），组数 $S = 32\text{KB} / (8 \times 64\text{B}) = 64 \Rightarrow s = 6$ ，因此地址切分为 `Tag[39:12]`（28位）、`Index[11:6]`（6位）、`Offset[5:0]`（6位）。

三种映射方式的典型权衡如下：

| 映射方式 | 组织参数 | 优点 | 缺点 | 典型应用 |
| :--- | :---: | :--- | :--- | :--- |
| **直接映射** | $W = 1$ | 无需路选MUX，命中快、面积小 | 冲突缺失严重 | 极低功耗微控制器 |
| **组相联** | $W = 2, 4, 8, 16$ | 兼顾低冲突缺失与合理面积/延迟 | 需多路Tag并行比较与替换维护 | 现代L1/L2/LLC主流 |
| **全相联** | $S = 1$ | 零冲突缺失，天然兼容变长页 | CAM全路比较功耗大、面积昂贵 | L1 TLB、小容量Victim Cache |

**硬件阵列与一次读查找（Load）的完整机理** ：Cache在硬件上由 **Tag & Meta Array** （存储各路 `Tag` 及有效位 `Valid` 、脏位 `Dirty` 或一致性状态 `State` ）、 **Data Array** （存储缓存行数据）以及按组（per-Set）维护的 **替换状态位** 构成。一次读访问按四步完成：

1. **组索引** ：用 `Index` 译码，选中唯一一组（Set）下的全部 $W$ 路 Tag 与 Meta；
2. **Tag比对** ：将输入地址的 `Tag` 与该组 $W$ 路的存储 `Tag` 并行比较，且要求对应路 `Valid == 1` ；
3. **命中判定** ：至多有一路匹配，形成独热向量 `Way Hit` ；若全路未匹配（ `|Way_Hit == 0` ），则判定 **Cache Miss** 并转入缺失处理；
4. **选路与选字** ：命中时用 `Way Hit` 驱动路选MUX挑出目标缓存行，再由 `Offset` 截取目标字节/字/双字返回给流水线，同时更新该组的替换位。

```text
                        Address: [ Tag | Index | Offset ]
                                    |      |        |
          +-------------------------+      |        +----------------------+
          |                                v                               |
          |          +-------------------------------------------+         |
          |          |        Index Decode -> Select Set         |         |
          |          +---------------------+---------------------+         |
          |                                |                               |
          |            +-------------------+-------------------+           |
          |            v                                       v           |
          |  +-------------------+                   +-------------------+ |
          |  |  Tag & Meta Array |                   |    Data Array     | |
          |  | [Way0 .. WayW-1]  |                   | [Way0 .. WayW-1]  | |
          |  | (V, D/State, Tag) |                   |   (Cache Lines)   | |
          |  +---------+---------+                   +---------+---------+ |
          |            |                                       |           |
          +---> [ W-Way Tag Compare & Valid ]                  |           |
                       |                                       v           |
                       +------> Way Hit (One-Hot) ------> [ Way MUX ]      |
                       |          (All 0 -> Miss)              |           |
                       v                                       v           v
                   Cache Miss                       [ Offset Byte/Word MUX ]
                                                               |
                                                               v
                                                           Read Data
```

### 1.3 并行/串行访问与Store写命中两阶段约束

- **读访问：并行 vs 串行权衡**
  - **并行访问（Tag与Data同拍读出）** ：读Tag的同时把该组所有Way的Data一并读出，比对出 `Way Hit` 后直接通过MUX选通。延迟最低，是 **L1 ICache/DCache** 的主流；缺点是每次访问都激活全部Way的Data SRAM，动态功耗高（部分设计借助 **路预测器 Way Predictor** 仅先激活预测路以省电）。
  - **串行访问（先Tag后Data）** ：先读Tag阵列确定命中的Way编号，再仅使能对应Way的Data SRAM。虽然多1拍以上延迟，但显著节省大阵列功耗，是 **L2/L3 Cache** 的标配。
- **写访问的固有约束：Store命中必须分两阶段**
  - Load可以“Tag与Data同拍读”，但 **Store绝不能在比对Tag的同一拍写入Data SRAM** ——在Tag比对完成前，硬件既不知道命中了哪一路、也不知道该行是否拥有写权限，盲写会破坏其他路的数据。
  - 因此Store写命中天然是 **两阶段操作** （先查Tag/权限确认 `Way Hit` ，下一拍再按字节写掩码写入目标Way的Data SRAM）。在单口SRAM上，这一写操作会与后续Load的读操作产生 **端口结构冒险** ；工程中常借助 **延迟写流水线（Delayed Write）** 或 **Store Buffer趁空闲拍/多Bank错峰写入** 来化解冲突。

### 1.4 缺失分类与替换策略

**缺失分类（3C + 一致性缺失）** ：

| 缺失类型 | 产生原因 | 核心缓解手段 |
| :--- | :--- | :--- |
| **强制缺失（Compulsory）** | 缓存块首次被访问（冷启动） | 增大块大小（但会加重缺失惩罚、冲突与伪共享）、硬件预取 |
| **容量缺失（Capacity）** | 程序工作集超过Cache总容量，块被替换后又再访 | 增大容量、采用抗扫描/抗颠簸的替换策略（如SRRIP/DRRIP） |
| **冲突缺失（Conflict）** | 总容量够用，但多个热点地址映射到同一Set互相踢出 | 提高相联度、Victim Cache、地址哈希索引（Hash Index） |
| **一致性缺失（Coherence）** | 多核下其他核写操作导致本地有效副本失效（含 **伪共享** ：两核读写同一缓存行的不同变量） | 数据结构按缓存行对齐隔离、改进一致性协议（如MOESI） |

**替换策略（LRU、Tree-PLRU与SRRIP/DRRIP）** ：当某Set全部Way均有效且发生缺失时，需选出一条牺牲块（Victim）替换（若存在 `Valid == 0` 的空路则优先填入空路）：

- **精确LRU（最近最少使用）** ：优先淘汰最久未访问的Way。理论局部性好，但 $W$ 路精确排序需 $W(W-1)/2$ 比特比较矩阵或复杂栈更新，当 $W \ge 8$ 时面积与时序开销过大。
- **Tree-PLRU（二叉树伪LRU）** ：对 $W$ 路仅需 $W - 1$ 比特构成满二叉树，每个内部节点用1比特记录 **“哪一侧子树更旧（下一次优先向哪侧淘汰）”** （约定 `0` 指向左子树， `1` 指向右子树）：
  - **访问更新** ：每当某Way被命中或新填入时，将根节点到该叶节点路径上的所有分支位 **置为指向另一侧** （即远离刚访问的Way，保护其不被淘汰；注意是直接置位而非翻转）；
  - **淘汰选择** ：需要替换时，从根节点沿各节点当前指针一路向下即可定位近似最久未用Way。该方案开销极小，是L1 Cache最常用的折中方案。

```text
  4-Way Tree-PLRU（仅需 3 bit: b0, b1, b2；0 指向左子树，1 指向右子树）

                  [ b0 ]          访问 Way 2（右侧的左叶）后更新：
                 /      \         - b0 置为 0（指向左半边，保护右半边）
            [ b1 ]      [ b2 ]    - b2 置为 1（指向 Way 3，保护 Way 2）
            /    \      /    \    - b1 保持不变
          Way0  Way1  Way2  Way3  若此时需要替换，沿 b0->b1 即可选出受害路
```

- **SRRIP与DRRIP（重引用间隔预测）** ：传统LRU将所有新块插入MRU端，在 **扫描污染（Scan，一次性流式遍历大数组挤出热集）** 与 **颠簸（Thrashing，循环工作集略大于Cache容量导致全员刚淘汰又再访）** 两类负载下会严重退化。
  - **SRRIP核心规则** ：为每个Way维护2-bit预测值 `RRPV` （ `0` 表示近期复用， `3` 表示最远复用）。新块插入时赋予 `RRPV = 2` （较远而非 `0` ），仅当该块 **再次被命中** 时才将其提升为 `0` ；替换时寻找 `RRPV == 3` 的Way，若不存在则全组所有Way的 `RRPV` 同时加1直到出现 `3` 。这样一次性扫描块很快在远端被淘汰，热工作集得以留存，成为现代L2/LLC主流策略。
  - **DRRIP扩展** ：面对循环工作集略超容量的Thrashing，SRRIP同样会退化；DRRIP在SRRIP与 **BRRIP** （绝大多数新块插入 `RRPV = 3` 、小概率插入 `2` ）之间动态切换，使部分工作集得以常驻Cache。

### 1.5 写策略与Writeback Buffer

- **写命中策略** ：
  - **写直达（Write-Through）** ：写L1同时写向下级Cache。无需 `Dirty` 位、一致性简单、抗软错误强，但占用大量下级写带宽。
  - **写回（Write-Back）** ：仅更新L1并置位 `Dirty` ，直到该块被替换或被远端Probe时才写回下级。大幅节省下级带宽，是 **现代高性能DCache标配** 。
- **写缺失策略** ：
  - **写分配（Write-Allocate）** ：先从下级将整行拉入Cache，再修改目标字节（通常配写回）。
  - **非写分配（No-Write-Allocate）** ：直接把写数据送向下级，不污染当前Cache（通常配写直达或流式非临时存储指令）。
- **Writeback Buffer（L1 DCache → L2之间的写回缓冲）** ：
  - 在写回Cache中，当发生缺失且选中的牺牲块（Victim）为脏时，若先同步等脏块写完下级总线再发读请求，会严重拉长关键缺失延迟。硬件在L1与L2之间设立 **Writeback Buffer** ，先将整行脏块暂存其中、立刻释放空间供新行回填，再由后台异步排空至L2（在写直达或不可缓存通道中，写缓冲还承担连续窄写的写合并）。
  - **关键正确性约束** ：后续新的L1缺失向L2发请求前必须先查Writeback Buffer，若命中则直接转发或先排空该脏行，防止从L2读回尚未落盘的旧值。
  - *层次边界提示* ：位于 **CPU后端与L1 DCache之间** 、服务单条Store指令的 **Store Buffer** 归属核内LSU，详见第4章。

---

## 2. 虚拟内存、TLB与VIPT协同

### 2.1 虚拟内存、多级页表与硬件遍历（RISC-V Sv39）

虚拟内存为每个进程提供独立且连续的虚拟地址空间，完成 **地址隔离、权限保护（R/W/X/U）与按需调页（Demand Paging）** 三项职责。操作系统通过 **页表（Page Table）** 将虚拟页号（VPN）映射到物理页帧号（PPN）。

采用 **多级页表** 而非单级平铺数组，是因为进程虚拟地址空间极其稀疏，多级树仅需为实际映射的区间分配下级页表内存。以 **RISC-V Sv39** （64位虚拟地址，低39位有效，高位 `VA[63:39]` 必须等于 `VA[38]` 的符号扩展，否则触发Page Fault；标准页4KB，每条PTE占8B，每页恰存512条PTE对应9位索引）为例，硬件 **页表遍历（Page Table Walk，PTW）** 逐级工作流程如下：

1. **取根地址** ：从控制寄存器 `satp.PPN` 得到顶级（L2）页表物理页基址；
2. **逐级读PTE** ：第 $i$ 级（ $i = 2, 1, 0$ ）计算物理地址 `PTE_Addr = Table_Base + VPN[i] * 8` ，直接向物理存储层次读取8字节PTE；
3. **判定节点类型与异常** ：
   - 若 `V == 0` 或遇到保留编码（ `R == 0 && W == 1` ），立即触发 **Page Fault（缺页异常）** 交由OS处理；
   - 若 `R == 0 && W == 0 && X == 0` ，该PTE是指向下一级页表的 **非叶子指针** ，取出其中 `PPN` 作为下一级基址继续遍历；
   - 若 `R/W/X` 非全0，则为 **叶子PTE** ，遍历提前终止：L2叶子对应 **1GB大页** ，L1叶子对应 **2MB大页** ，L0叶子对应 **4KB标准页** （大页要求低位未用 `PPN` 字段必须为0，否则错位触发Page Fault）；
4. **拼装物理地址与属性校验** ：校验读写执行/特权级权限及 `A/D` 状态位，将叶子 `PPN` 与对应页内偏移拼出最终56位物理地址。

```text
  Sv39 Virtual Address (39 bits effective):
 +-------------+-------------+-------------+--------------------+
 | VPN[2] (9b) | VPN[1] (9b) | VPN[0] (9b) | Page Offset (12b)  |
 +------+------+------+------+------+------+---------+----------+
        |             |             |                |
        v             |             |                |
  [ satp.PPN ]        |             |                |
        +--> L2 PTE --+             |                |  (R/W/X非全0 -> 1GB大页)
                |     v             |                |
                +--> L1 PTE --------+                |  (R/W/X非全0 -> 2MB大页)
                        |           v                |
                        +--------> L0 PTE            |
                                       |             |
                                       v             v
                           +---------------+--------------------+
  Physical Address (56b):  |   PPN (44b)   | Page Offset (12b)  |
                           +---------------+--------------------+
```

- **大页（Superpage）的价值** ：中间级叶子PTE不仅缩短遍历步数，还让单个TLB表项即可覆盖2MB或1GB连续空间，成百倍提升 **TLB覆盖范围（TLB Reach）** ，显著降低大数据/数据库负载的TLB缺失率。
- **PTE状态位与内存缓存属性** ：
  - **A（Accessed）与D（Dirty）位** ：辅助OS判断页面近期是否被访问/修改以决定换出与写回。硬件在写访问命中一条 `D == 0` 的干净页表项时，绝不能静默放行，必须按架构规范由硬件自动回写置位（如RISC-V `Svadu` ）或触发Page Fault交由OS置位。
  - **可缓存性属性（Cacheable vs Uncacheable/MMIO）** ：地址转换同时决定该物理地址能否进入Cache——设备寄存器等MMIO空间被标记为不可缓存（由物理内存属性 **PMA** 或页表属性 **Svpbmt** / x86 PAT / ARM MAIR指定），访存必须绕过Cache直达总线。

### 2.2 TLB多级组织、表项与查找流程

若每次取指或Load/Store都执行3~4次访存查页表，性能会彻底崩塌。 **TLB（Translation Lookaside Buffer）** 本质上是叶子PTE的专用高速缓存，常见两级组织：

- **L1 ITLB / L1 DTLB** ：分离服务取指与访存，容量小（如32~64项）、单周期命中，通常采用 **全相联（CAM）** 结构，以便在统一表内同时容纳4KB/2MB/1GB混合页大小而无需固定Index位。
- **L2 STLB（Shared / Unified TLB）** ：大容量（如512~2048项）、多路组相联，工程上常按页大小拆分为独立子表（如大容量4KB组相联表 + 小容量2MB/1GB全相联或组相联表）并行查找，避免混页导致Index位不统一。

典型TLB表项字段如下：

```text
 +-------+------+---+-------+-----------+-----+-------------------+------+
 | Valid | ASID | G |  VPN  | Page Size | PPN | Perm (R/W/X/U/A/D)| Attr |
 +-------+------+---+-------+-----------+-----+-------------------+------+
```

**一次TLB查找的完整步骤** ：

1. **地址与空间匹配** ：将输入 `VPN` 与各有效表项的 `VPN` 比对——按表项的 `Page Size` 屏蔽低位（4KB比全部27位、2MB屏蔽低9位、1GB屏蔽低18位），同时要求 `G == 1` 或表项 `ASID == 当前进程ASID` ；
2. **权限与属性检查** ：命中后检查操作类型（取指/读/写）和当前特权级是否满足 `R/W/X/U` 权限（以及写操作时的 `D` 位），违例则产生Page Fault；
3. **输出物理页号** ：校验通过后，将表项 `PPN` （大页则用输入 `VPN` 对应低位补齐）与内存属性 `Attr` 送往Cache通路；若未命中，则向L2 STLB查询，均缺失时启动PTW。

### 2.3 ASID、Page Walk Cache与TLB Shootdown

- **ASID（地址空间标识符）与Global位（G）** ：不同进程拥有重叠的虚拟地址区间。引入 `ASID` 参与Tag比对后，上下文切换时无需清空整个TLB；内核共享页面置位 `G = 1` ，忽略 `ASID` 匹配以便所有进程共用表项。
- **硬件PTW、Data Cache缓存与Page Walk Cache（PWC）** ：
  - 与软件管理TLB（如早期MIPS，TLB缺失陷入OS查表）不同，现代主流架构（x86/ARM/RISC-V）均采用 **硬件PTW状态机** 。关键点在于：**页表本身位于物理内存中，且PTE会被正常缓存在Data Cache（L1D/L2）里** ；硬件PTW直接使用物理地址访问Cache读PTE，**不会递归触发TLB查找**。
  - 由于相邻虚拟页共享上层L2/L1页表节点，硬件PTW常内建小容量 **PWC** （以 `VPN[2]` 或 `VPN[2:1]` 索引）缓存中间级非叶子PTE。命中PWC即可直接跳至最后一级L0页表，将3~4次串行访存压缩为1次。
- **TLB一致性与Shootdown** ：TLB不参与普通硬件Cache一致性协议。OS修改页表权限或解除映射后，必须在本核执行刷新指令（如RISC-V `SFENCE.VMA` ），并在多核下通过核间中断（IPI）通知其他核心刷新对应TLB项，这一高开销过程称为 **TLB Shootdown** 。

### 2.4 Cache与TLB协同：VIPT原理与别名解法

每次访存既要查TLB做虚实转换，又要查Cache取数据，两者先后次序衍生出四种寻址架构：

| 架构类型 | Index来源 | Tag来源 | 命中延迟 | 核心优缺点与适用场景 |
| :--- | :---: | :---: | :---: | :--- |
| **PIPT** | 物理地址 | 物理地址 | 较长（串行） | 必须先等TLB译出物理地址才能索引Cache；天然无同名与别名问题，适合 **L2/LLC** |
| **VIVT** | 虚拟地址 | 虚拟地址 | 最短 | 命中时可绕过TLB；但存在严重的 **同名异义（Homonym）** 与 **同义别名（Synonym）** 问题，现代核极少采用 |
| **VIPT** | 虚拟地址 | 物理地址 | 短（并行） | 虚地址Index与TLB译码 **同拍并行** ，再用物理Tag校验；兼具低延迟与高正确性，是 **L1标配** |
| **PIVT** | 物理地址 | 虚拟地址 | 较长 | 集合了PIPT的高延迟与VIVT的同名/别名缺陷，工程中不采用 |

虚拟地址引入的两类经典一致性陷阱必须严格区分：

- **同名异义（Homonym）** ：不同进程的 **相同虚拟地址** `VA` 映射到 **不同物理地址** `PA1` / `PA2` 。在VIVT中切换进程若不冲刷Cache或加ASID标签，会误读上一进程的数据；而 **VIPT使用物理Tag，天然免疫同名异义** 。
- **同义别名（Synonym / Aliasing）** ： **不同虚拟地址** `VA1` / `VA2` 映射到 **同一个物理地址** `PA` （常见于共享内存、写时复制）。若两者的Index不同，会在同一L1 Cache的两个不同Set里同时缓存同一物理块的两份副本，修改一处将导致另一处读到过期数据。

**VIPT两阶段并行访问机制** ：利用 **页内偏移（Page Offset）在虚实转换前后保持不变** 的特性，将原本串行的“先TLB、后Cache”折叠为并行流水：

1. **并行查找阶段** ：直接用虚拟地址的 `Index` 驱动Cache SRAM读出对应Set全部 $W$ 路的 Tag 与 Data，**同一拍** 将虚拟地址的 `VPN` 送入 L1 TLB 进行翻译；
2. **物理校验阶段** ：L1 TLB输出物理页号 `PPN` 构成物理Tag，与刚才读出的 $W$ 路物理Tag并行比对，选出唯一命中的Way并输出目标字。

```text
  Virtual Address (alias-free case s + b = p, where Physical Tag == PPN):
 +-----------------------------+-------------------+----------------+
 |            VPN              |   Index (s bits)  | Offset (b bits)|
 +--------------+--------------+---------+---------+-------+--------+
                |              |<------ Page Offset (p bits) ------>|
                |                        |                 |
                v                        v                 |
        +---------------+      +-------------------+       |
        |    L1 TLB     |      | Cache Tag & Data  |       |
        +-------+-------+      +---------+---------+       |
                |            (Parallel)  |                 |
                v                        v                 |
               PPN -----------> [ Physical Tag Cmp ]       |
                                         |                 |
                                         v                 v
                                    Way Hit ---> [ Way MUX & Word Sel ]
```

> **Tag位宽细节** ：若 $s + b < p$ （例如每路2KB、4KB页），物理Tag除了 `PPN` 外还包含页内偏移的高位；若 $s + b > p$ （Index借用了 `VPN` 低位），物理Tag仍须保存 **完整 `PPN`** （不能省去与Index重叠的位），否则不同 `PPN` 落入同一虚拟Index时会发生假命中。

**天然免别名条件** ：只要Index位全部落在页内偏移之内，无论虚拟页号VPN如何变化，虚地址算出的Set Index永远等于物理Index，VIPT在功能上完全等价于PIPT，天然杜绝别名：

$$
s + b \le p \iff \frac{C}{W} = \text{Way Size} \le \text{Page Size}
$$

以4KB页（ $p = 12$ ）为例：32KB 8-Way（每路4KB）或64KB 16-Way（每路4KB）天然无别名；而64KB 4-Way（每路16KB， $s+b = 14$ ）会借用VPN最低2位作为Index，这两位称为 **虚地址颜色位（Virtual Color）** ，存在别名风险。

**大容量L1超过页大小时的四种典型解法** ：

1. **提升相联度或增大最小页尺寸** ：维持 $\text{Way Size} \le \text{Page Size}$ （最直接，代价是更多路Tag比较器与功耗）；
2. **OS页着色（Page Coloring）** ：操作系统在建立共享映射时约束不同虚拟地址的颜色位保持一致，从软件侧消除别名；
3. **L1本地全色集反查（All-Color Probing）** ：当L1缺失准备回填时，顺带遍历其余 $2^{s+b-p} - 1$ 个可能的颜色Set（如2位颜色则查其余3个Set），若发现相同物理Tag则先将其搬移或驱逐，确保L1内同物理块唯一；
4. **L2目录记色（Directory Color Tracking，香山等大容量L1主流方案）** ：L2目录为该核缓存的每一行额外记录它存入L1时的颜色位；当新请求以不同颜色缺失并到达L2时，L2发现该核已用旧颜色持有此块，便先发带旧颜色的Probe精确驱逐L1旧副本，再按新颜色返回数据，在硬件层彻底屏蔽别名且无需L1盲查所有颜色Set。

> *补充* ：只读L1 ICache即使存在同义别名也不会产生写脏旧值问题，软件修改指令页或自修改代码由显式同步指令刷新处理。

---

## 3. 高性能与多级Cache微架构

### 3.1 非阻塞Cache（Non-Blocking）与MSHR

**为什么必须有MSHR？** 传统阻塞式Cache在发生一次缺失并等待L2/DRAM返回的数十至上百周期内，必须冻结后续全部访存，缺失状态隐含在停住的流水线里。现代乱序核为了挖掘 **存储级并行（MLP）** ，采用 **非阻塞Cache（Lockup-Free Cache）** ，支持 **Hit-under-Miss** （缺失期间继续服务命中请求）与 **Miss-under-Miss** （同时并发多个在途缺失）。一旦流水线在发出缺失请求后立刻释放去服务其他访存，下级数据会在几十拍后 **异步、甚至乱序** 返回——硬件必须配备一张专门的 **在途缺失追踪表** 来托管所有未决缺失，这就是 **MSHR（Miss Status Holding Register，缺失状态保持寄存器）** 。

**MSHR的两层硬件结构** ：

- **主表项（Miss Entry，按Cache Line分配）** ：每条Entry追踪一个正在向下级请求的缺失缓存行，记录 `Valid` 、 **物理块地址（Block Addr）** 、下级总线 **事务ID（如TileLink `source` ）** 及当前协议状态（如 `WAIT_GRANT` / `REFILL` ）。物理块地址用于后续缺失做CAM匹配合并；事务ID用于在数据异步乱序返回时“对号入座”。
- **子表项（Sub-entry，按访存请求分配）** ：挂在对应主表项下，记录所有正在等待这一缓存行的核内指令信息——包括目标指令/物理寄存器号、块内偏移与访存宽度、读写类型（若是 **Store Miss** 还需记录写数据与字节掩码，或标记待Store Buffer回填后写入）。

**从Miss到Refill的完整4步生命周期** ：

1. **查表与分配/合并（Allocate / Coalesce）** ：L1 Tag查表缺失后，先检查 **Writeback Buffer** 防止从下级读到未落盘旧值，再将缺失块地址与全部有效MSHR主表项做CAM比对：
   - **主缺失（Primary Miss，未命中MSHR）** ：分配一条空闲Entry，绑定事务ID并向下级总线（如 [TileLink](07_tilelink_and_noc.md) A通道）发送读/获取写权限请求；
   - **二次缺失（Secondary Miss，命中已有Entry）** ：说明该行已在途，**不再重复发总线请求** ，仅在该Entry下追加一条Sub-entry实现缺失合并。
2. **释放通路并发执行** ：请求登记入MSHR后，Cache主流水线立即释放，继续服务后续Cache命中或向其他空闲MSHR Entry登记新的缺失。
3. **异步返回、驱逐与回填（Refill & Wakeup）** ：下级返回突发数据并携带事务ID，硬件按ID索引到对应MSHR Entry：
   - 配合 **关键字优先（Critical Word First / Early Restart）** ，先收到处理器急需的那一拍即可立即转发给对应Sub-entry的等待Load，不必等整行多拍传完；
   - 在目标Set中选出Victim路（若Victim有效且为脏，先将其送入Writeback Buffer异步写回L2），随后将完整新行写入Tag/Data SRAM，并按全部Sub-entry唤醒剩余等待Load或合并pending Store。
4. **释放与边界处理** ：回填及全部子请求响应完成后回收Entry与事务ID。
   - **容量反压** ：MSHR主表项数（L1D常见8~16项）直接决定最大并发缺失块数（MLP上限）；当Entry满或某行Sub-entry满时，Cache向流水线返回 **重放（Replay）** 或反压信号，稍后重试。
   - **一致性竞态** ：若MSHR在途等待期间收到下级针对同一块的远端 **Probe/Snoop** ，必须按协议阻塞或延迟响应，避免与未完成的Grant/Refill产生状态竞态（详见 [07_tilelink_and_noc.md](07_tilelink_and_noc.md) ）。

```text
  L1 Tag Miss (Check Writeback Buffer first to avoid stale data)
        |
        v
  +--------------------------------------------------------------------+
  |                            MSHR Table                              |
  |  Entry 0: [Valid | Block Addr | TxID=0 | State=WAIT_GRANT]         |
  |             +--> Sub-entry 0: Load  #3 (off=0x04, dst=P12)         |
  |             +--> Sub-entry 1: Load  #7 (off=0x18, dst=P19) [Merge] |
  |  Entry 1: [Valid | Block Addr | TxID=1 | State=WAIT_GRANT]         |
  |             +--> Sub-entry 0: Store #9 (off=0x20, mask, wdata)     |
  +---------------------------------+----------------------------------+
                                    |
     Primary Miss (New Block Addr)  |  Secondary Miss (Hit MSHR Entry)
     Alloc Entry -> Send L2 Request |  Append Sub-entry only (No Bus Req)
     (e.g. TileLink A: Acquire)     |
                                    v
                       Lower Interconnect / L2 Cache
                                    |
     Data Return by TxID (GrantData) -> Critical Word First Forward
     -> Evict Dirty Victim (to WBB) -> Refill L1 Tag/Data
     -> Wakeup All Sub-entries -> Free MSHR Entry
```

### 3.2 多Bank交织与并发访问

超标量处理器每拍常需执行2~3路并发Load/Store或跨行宽取指。真正的多端口SRAM面积近似随端口数平方增长，因此工程中普遍将大容量的Data Array按地址低位切分为多个独立单口SRAM **Bank** ：

- **DCache多Bank与Tag并发访问** ：
  - **Data按块内偏移交织（Offset-Interleaved）** ：以块内字/双字偏移的低位作为Bank Index（例如64B行拆为8个8B Bank）。同拍访问不同Bank的多个Load可完全并行读出，且单行Refill可单拍并行写入全部8个Bank；仅当两笔访存落入同一Bank且无法共享读数据时发生 **Bank Conflict** ，由仲裁器放行一笔、推迟另一笔。
  - **Tag Array如何配合多路并发？** Tag是按Set `Index` 索引的，不会因Data按Offset分Bank而自动多口化。因为Tag SRAM容量远小于Data SRAM，工程上通常采用 **Tag Array多副本复制** （每条Load流水线独享一份单口Tag副本，Refill/Probe时同步更新全部副本）或小尺寸多口Tag SRAM；另一种方案是Tag与Data统一按 `Index` 低位分Bank，但同拍访问同一Set/同一行的两笔Load会产生Bank冲突。
- **ICache奇偶双Bank（解决跨Cache Line取指）** ：处理器宽取指（例如单拍取32B）经常跨越两条相邻64B缓存行的边界。将ICache按 `Index[0]` 划分为 **偶行Bank（Even）** 与 **奇行Bank（Odd）** 后，任意连续取指窗口最多跨越相邻1个偶行和1个奇行，两个Bank可 **单拍并行读出** 并拼接出完整连续指令块，消除跨行气泡。需要注意的边界是 **跨4KB页边界取指** ：两半位于不同虚页，通常无法在单口ITLB下单拍完成两次翻译，会拆分为两拍处理。

### 3.3 硬件预取器（Hardware Prefetcher）

**基本工作机制与安全边界** ：硬件预取器旁路监听Cache的访问流或缺失流，在硬件训练表中识别出地址规律后，在处理器真正执行到对应指令前 **推测性地提前发出预取请求** ，将数据拉入Cache（或专用预取缓冲）以隐藏长访存延迟。硬件预取必须严守两条安全铁律：

1. **遇4KB页边界必须截断** ：虚拟地址连续并不代表物理页连续，下一页可能未映射、属于其他进程或是不可缓存的MMIO，物理预取器（或未查TLB的虚地址预取器）不得盲目跨页预取；
2. **推测静默、绝不触发异常** ：若预取地址在TLB缺失或权限不符，必须直接静默丢弃，绝不能引发Page Fault或破坏程序精确异常语义。

评估预取器优劣的核心四维指标为： **覆盖率** （消除了多少缺失）、 **准确率** （预取块实际被用到的比例）、 **及时性** （是否在需要前到达）与 **Cache污染** （是否挤掉了热块；现代核常配 **预取节流 Throttling** 在准确率下降或带宽饱和时自动降速）。

| 预取器类型 | 核心原理 | 适用模式与典型位置 |
| :--- | :--- | :--- |
| **Next-Line** | 访问块 $X$ 时自动预取 $X + 1$ （或 $X + 1 \sim X + k$ ） | 实现极简，极适合顺序流，常用于 **L1 ICache** |
| **Stride（步长）** | 按PC或区域记录上次地址与步长 $\Delta$ ，稳定命中后预取 $A + d\Delta$ | 结构体数组、矩阵列访问，常用于 **L1 DCache** |
| **Stream（流式）** | 监控一段连续地址窗口的递增/递减趋势，动态维护领先预取距离 | 大块连续内存扫描、多媒体流，常用于 **L1/L2** |
| **BOP（Best-Offset）** | 维护近期请求表（RR Table），周期性对一组候选偏移量打分并择优预取 | 兼顾非线性局部偏移与及时性，常用于 **L2 Cache** |

### 3.4 多级Cache包含策略与L1 I/D对比

**多级Cache包含策略（Inclusive / Exclusive / NINE）** ：私有L1与共享L2/L3之间的数据集合关系决定了容量利用率、替换互相干扰以及多核一致性监听代价：

| 策略 | 集合约束 | 优点 | 缺点 |
| :--- | :--- | :--- | :--- |
| **Inclusive（包含式）** | $\text{L1} \subseteq \text{L2}$ | L2天然充当 **Snoop Filter** ：远端Probe若未命中L2则必不在L1，无需打扰核心 | L2驱逐某块时必须 **反向失效（Back-Invalidation）** L1对应块（若L1为脏还需写回）；相同数据在两级重复占位 |
| **Exclusive（互斥式）** | $\text{L1} \cap \text{L2} = \emptyset$ | 总有效容量等于 $\text{L1} + \text{L2}$ ，无重复浪费；L2相当于大容量Victim Cache | L1每驱逐 **干净或脏块** 均需写回L2，带宽压力大；需额外目录过滤Probe |
| **NINE（非包含非互斥）** | 无强制约束 | L2驱逐时无需反向失效L1，简化替换且避免误杀L1热点块 | Snoop仍需依赖独立目录（如L2/L3全核目录）追踪L1副本 |

**为什么现代大L1处理器普遍转向NINE或Exclusive？** 除了容量重复浪费，Inclusive存在致命的 **包含性牺牲（Inclusion Victim / 时间局部性失配）** 问题：L1内部的高频命中不会送往L2，L2的替换策略（如LRU）误以为这些块“长期未被访问”而将其选为牺牲块，随后发出的反向失效会直接把L1中最热的数据强行杀掉。因此当L1容量相对L2不再微小时，采用 **NINE + 独立Snoop Filter/目录** 往往在性能与面积上更优。

**L1 ICache与L1 DCache微架构总览对比** ：虽然两者共用VIPT与组相联理论框架，但访问特征截然不同，造就了前述各项微架构差异：

| 对比维度 | L1 ICache（指令缓存） | L1 DCache（数据缓存） |
| :--- | :--- | :--- |
| **读写与缓冲** | 纯只读，无 `Dirty` 位、无Store Buffer与Writeback Buffer；非一致ICache（如RISC-V/ARM）代码自修改靠软件 `FENCE.I` 排空数据侧后刷新（x86由硬件监听维护） | 读写并存，需 `Dirty` 位、字节写掩码、Write-Back，并配合LSU Store Buffer与Writeback Buffer |
| **互连与一致性层级** | 通常仅需非一致只读通道（如 [TileLink](07_tilelink_and_noc.md) **TL-UL / TL-UH** `Get` ）或只读共享权限 | 必须支持完整多核缓存一致性协议（如 **TL-C** 五通道 Acquire/Probe/Release） |
| **访问粒度与组织** | 宽行连续取指（如单拍32B~64B），常配 **奇偶双Bank** 消除跨行气泡 | 随机标量/向量细粒度访存（1B~16B+），常配 **Data多Bank交织 + Tag复制** 支持多端口并发 |
| **缺失并发与预取** | 顺序性强，通常1~2个MSHR项即可；常配Next-Line或 **FDIP** （取指导向预取，利用分支预测提前送入FTQ的目标地址预取指令） | 乱序后端MLP高，需8~16+个MSHR项支持高并发Miss-under-Miss，配Stride/Stream预取 |
| **扩展辅助位** | 常附带 **预译码位（Pre-decode）** 标记RVC指令边界与分支类型，减轻前端译码压力 | 常配合LSU完成Store-to-Load转发、原子操作（AMO）与ECC检错纠错 |

---

## 4. 乱序访存引擎（LSU）与端到端访存流水

### 4.1 LSU的核心使命：为什么乱序核不能直接读写DCache？

对于普通ALU指令，寄存器依赖在译码/重命名阶段（RAT）就已经完全确定，发射队列只需等操作数就绪即可乱序执行。但 **Load/Store指令访问的是内存地址，地址在执行阶段（AGU）算出之前是未知的** ，再加上推测执行与多核共享，乱序核绝不能让访存指令直接读写L1 DCache，必须在后端与L1 DCache之间引入 **LSU（Load-Store Unit，访存引擎）** 来解决三大难题：

- **推测写隔离（Speculation Isolation）** ：Store指令在 **ROB提交（Commit）** 前都处于推测态，可能因分支误预测或异常被冲刷。Store必须先暂存在核内队列中，绝不能提前修改L1 DCache污染架构状态。
- **动态内存依赖（Unknown Address Dependency）** ：若一条年轻Load比前面某条年老Store更早算出地址并提前访存，而两者恰好访问同一地址，年轻Load就会从L1 DCache读到过期旧值（违反程序序RAW依赖）。
- **精确异常与多核访存序** ：MMIO外设访问具有副作用、不可推测执行；同时已提前读出数据但尚未提交的Load，还必须防备多核外部失效请求破坏内存一致性模型。

**核内LSU队列与下级Cache缓冲的拓扑边界** ：LQ/SQ/SB服务于 **核内单条指令（1B~8B/向量，维护程序序与推测回滚）** ，位于后端与L1 DCache之间；MSHR/Writeback Buffer服务于 **缓存行（64B，维护总线事务与脏行驱逐）** ，位于L1 DCache与L2之间，二者层次截然不同：

```text
  OoO Backend (Rename / Issue Queue / ROB / AGU)
         |  译码分派按程序序入队，退休按序提交
         v
  +----------------------------------------------------------+
  |  LSU (In-Core: Per-Instruction & Program Order)          |
  |  - Load Queue (LQ)   : Track in-flight, uncommitted Load |
  |  - Store Queue (SQ)  : Track in-flight, uncommitted Store|
  |  - Store Buffer (SB) : Hold committed Store draining->L1 |
  +----------------------------+-----------------------------+
                               |  指令级访存 / 转发 / 排空写
                               v
  +----------------------------------------------------------+
  |  L1 DCache (64B Cache-Line & Bus Transaction Level)      |
  |  - MSHR              : Track outstanding L2 miss lines   |
  |  - Writeback Buffer  : Hold evicted dirty lines -> L2    |
  +----------------------------+-----------------------------+
                               |  TileLink / 片上互连
                               v
                        L2 Cache / LLC
```

### 4.2 LQ、SQ与Store Buffer的组织及生命周期

LSU的核心数据结构由三部分组成（工程上常把 **SQ与SB合并为同一循环队列的前后两段** ，用 `Commit Pointer` 分隔“未提交的推测Store”和“已提交待写L1的Store”）：

- **Load Queue（LQ，循环队列）** ：在Dispatch阶段按程序序分配表项，记录 `Valid` 、 `Age/ROB ID` 、 `AddrValid` 、 **物理地址** 、访问字节掩码、 `Executed` （是否已读L1）、目标物理寄存器及违例/异常标记。
- **Store Queue（SQ，循环队列）** ：在Dispatch阶段按程序序分配表项，因为Store的地址与数据可由不同发射口分别就绪，表项同时追踪 `AddrValid + 物理地址` （由 **STA** 填入）与 `DataValid + 写数据/字节掩码` （由 **STD** 填入）以及 `Committed` 标记。
- **Store Buffer（SB）** ：承接已通过ROB按序Commit的Store，使其立即从ROB退休而不阻塞流水线，并在后台趁L1 DCache空闲拍或按序将写数据落入L1（期间可对同一缓存行的连续窄写做 **Write Combining 写合并** ）。由于SB里的写尚未全部进入L1，**后续Load转发查找必须同时覆盖SQ与SB** 。

**Load指令的生命周期** ：

1. **按序入队（Dispatch）** ：在LQ尾部分配表项并记录当前SQ尾指针（标识“哪些Store比自己更老”）；
2. **地址计算与翻译（AGU + DTLB）** ：源基址寄存器就绪后由AGU算出虚地址，送入L1 DTLB译出物理地址并检查权限与属性，填入LQ；
3. **并行访存与转发** ：同拍发起VIPT L1 DCache读与SQ/SB年龄匹配转发查询；若命中（或转发成功）则写回物理寄存器并唤醒后续依赖指令；若L1 Miss则登记MSHR等待异步唤醒或触发Replay；
4. **按序提交与出队（Commit）** ：到达ROB队头且确认无异常、无内存序违例后，释放LQ表项。

**Store指令的生命周期** ：

1. **按序入队（Dispatch）** ：在SQ尾部分配表项；
2. **STA与STD分离乱序执行** ：地址计算与DTLB翻译（STA）和数据准备（STD）独立就绪并各自填入SQ；**STA算出物理地址后立刻反查LQ** ，检查是否有更年轻的Load提前读走了旧值；
3. **按序提交入SB（Commit）** ：到达ROB队头且地址/数据均无异常后标记 `Committed` 进入SB段，此时Store正式成为架构可见写，ROB立即释放该指令；
4. **后台排空写L1（Drain）** ：SB按序向L1 DCache发起两阶段写（若写缺失则经MSHR获取写权限并写分配），写完后释放SB表项。

**两类关键边界访存处理** ：

- **不可缓存 / MMIO访存** ：读写外设寄存器具有不可逆副作用（如读清中断状态），**严禁推测执行** 。DTLB/PMA识别为Uncacheable后，LSU必须阻止其提前发总线，直等到该指令成为ROB队头（确保不会再被冲刷）后再直接绕过L1 DCache发往总线。
- **跨行未对齐访存（Unaligned / Split Access）** ：单条指令访问跨越64B缓存行（甚至4KB页）边界时，LSU将其拆分为高低两笔微访存分别查DTLB与DCache，Load读回后移位拼接，Store则按掩码拆写两行。

### 4.3 Store-to-Load转发与内存依赖消歧

**Store-to-Load转发（Forwarding）** ：在乱序核中，年老Store往往还在SQ/SB里尚未写入L1 DCache，紧随其后的年轻Load若从L1读就会读到旧数据。转发机制让Load直接拿到核内最新写数据：

1. **地址筛选** ：用Load地址与SQ/SB中所有 **比该Load更老** 且 `AddrValid == 1` 的表项做CAM比对（常先用页内偏移低位快速初筛，再用DTLB译出的 **物理地址** 精确确认，避免同义别名漏匹配）；
2. **年龄优先选最新** ：可能同时命中多条年老Store（对同一地址多次写），经 **年龄优先编码器（Age-Priority Select）** 选出 **最年轻的那一条匹配Store** （程序序上离Load最近的写），用其数据覆盖L1 DCache读出结果。

转发中的两大高频硬件坑点：

- **地址命中但数据未就绪（Addr Ready, Data Not Ready）** ：匹配到年老Store但 `DataValid == 0` ，无法立即拿到数据，Load必须挂起等待或触发 **Replay重放** ；
- **部分字节重叠（Partial Overlap）** ：例如年老Store仅写了低2字节，年轻Load要读完整4字节（或数据分散在多条年老Store与L1中）。简化设计遇到部分重叠直接阻塞/重放Load，等待相关Store排空写入L1后再重读；高性能设计则按字节掩码将SQ/SB中对应字节与L1读出字节做 **逐字节合并（Byte-Level Merge）** 。

**内存依赖消歧（Memory Disambiguation）** ：当Load地址就绪、准备发射访存时，SQ中可能仍存在更老的Store尚未算出地址（ `AddrValid == 0` ）。硬件有三种演进策略：

| 消歧策略 | 核心机制 | 优点 | 缺点 |
| :--- | :--- | :--- | :--- |
| **保守阻塞（No Speculation）** | 只要存在更老的未知地址Store，一律阻塞该Load | 绝不发生Load-Store违例，硬件极简 | 严重串行化访存，大幅损失MLP与IPC |
| **激进推测（Speculative Load）** | 赌两者地址不冲突，直接放行Load提前读L1；待年老Store算出地址后反查LQ检违例 | 最大化释放乱序访存并行度 | 一旦赌错触发流水线冲刷重放，开销大 |
| **动态依赖预测（如Store Set）** | 记录历史上发生过违例的Load/Store PC集合，命中预测表时让该Load定向等待对应Store，其余放行 | 兼顾高并行度与极低违例重放率 | 需额外预测表（SSIT/LFST）维护开销 |

**两类内存序违例与重放恢复** ：

- **核内Load-Store违例（RAW Violation）** ：年老Store通过STA算出物理地址后，立即反查LQ中所有 **比自己更年轻且已执行（ `Executed == 1` ）** 的Load；若地址重叠，说明年轻Load提前读走了旧值，立即触发冲刷（Flush）并从该违例Load处重新取指执行。
- **多核外部监听违例（Snoop / Coherence Violation）** ：当某条Load已经提前读出数据、但尚未在ROB提交时，若L1 DCache收到其他核对该缓存行的失效请求（Probe/Invalidate），LQ监听到地址匹配即判定该Load可能破坏多核内存序（如Load-Load重排违例），标记违例并在提交前重放，从而在单核LSU侧支撑上层内存一致性模型。

### 4.4 端到端全景：一条Load/Store指令的完整微架构旅程

下面将全篇四章的所有核心部件（LSU队列、DTLB/PTW、VIPT L1 DCache、MSHR、Writeback Buffer、L2）串联为一条完整的端到端访存通路：

```text
  [Load Pipeline]
  Dispatch (LQ) -> AGU (VA) -+-> L1 DTLB (VPN->PPN; Miss->STLB/PWC/PTW) --+
                             +-> VIPT L1D (VA Index: Read Tag & Data) ----+-> Phys Tag Cmp
                             +-> SQ / SB  (Age-Priority Forward Match) ---+        |
                                                                                   v
    * Hit / Forward : Forward override or byte merge -> Write PRF & Wakeup -> ROB Commit (Free LQ)
    * L1 Miss       : Check WBB -> Alloc/Merge MSHR -> L2 Return by TxID -> Refill & Wakeup Load

  [Store Pipeline]
  Dispatch (SQ) -+-> STA: AGU (VA) -> L1 DTLB (PA) -> Fill SQ & Snoop LQ (Detect RAW Violation)
                 |
                 +-> STD: Src Data Ready -----------> Fill SQ Data & Byte Mask
                                  |
                                  v
    ROB Commit -> Move to Store Buffer (SB: Write Combining & Load Forward)
               -> Background 2-Stage Write to L1D (Miss via MSHR; Dirty Victim -> WBB -> L2)
```
