# 数字电路

## 目录

- [一、逻辑门与逻辑代数](#一逻辑门与逻辑代数)
  - [1.1 二值逻辑与基本逻辑门（Logic Gates）](#11-二值逻辑与基本逻辑门logic-gates)
  - [1.2 逻辑代数的基本定律与规则（Boolean Algebra）](#12-逻辑代数的基本定律与规则boolean-algebra)
  - [1.3 逻辑函数的标准形式（Canonical Forms）](#13-逻辑函数的标准形式canonical-forms)
  - [1.4 逻辑函数的化简方法（Logic Minimization）](#14-逻辑函数的化简方法logic-minimization)
- [二、组合逻辑电路](#二组合逻辑电路)
  - [2.1 组合逻辑电路的基本概念、分析与设计](#21-组合逻辑电路的基本概念分析与设计)
  - [2.2 竞争-冒险现象与消除方法（Race & Hazard）](#22-竞争-冒险现象与消除方法race--hazard)
  - [2.3 多路选择器（MUX）](#23-多路选择器mux)
  - [2.4 译码器（Decoder）](#24-译码器decoder)
  - [2.5 优先编码器（Priority Encoder）](#25-优先编码器priority-encoder)
  - [2.6 半加器与全加器（Half Adder & Full Adder）](#26-半加器与全加器half-adder--full-adder)
  - [2.7 行波进位加法器（RCA）与超前进位加法器（CLA）](#27-行波进位加法器rca与超前进位加法器cla)
  - [2.8 数值比较器（Comparator）](#28-数值比较器comparator)
  - [2.9 桶形移位器（Barrel Shifter）](#29-桶形移位器barrel-shifter)
  - [2.10 奇偶校验器（Parity Generator / Checker）](#210-奇偶校验器parity-generator--checker)
  - [2.11 二进制码与格雷码转换器（Binary-Gray Converter）](#211-二进制码与格雷码转换器binary-gray-converter)
  - [2.12 算术逻辑单元（ALU）](#212-算术逻辑单元alu)
  - [2.13 固定优先级仲裁器（Fixed-Priority Arbiter）](#213-固定优先级仲裁器fixed-priority-arbiter)
- [三、时序逻辑电路](#三时序逻辑电路)
  - [3.1 时序逻辑电路的基本概念、分析与设计](#31-时序逻辑电路的基本概念分析与设计)
  - [3.2 锁存器与触发器原理及特性方程（Latches & Flip-Flops）](#32-锁存器与触发器原理及特性方程latches--flip-flops)
  - [3.3 时序分析、亚稳态与跨时钟域基础（STA & CDC）](#33-时序分析亚稳态与跨时钟域基础sta--cdc)
  - [3.4 D触发器（D Flip-Flop）](#34-d触发器d-flip-flop)
  - [3.5 JK触发器与T触发器（JK & T Flip-Flop）](#35-jk触发器与t触发器jk--t-flip-flop)
  - [3.6 寄存器堆（Register File）](#36-寄存器堆register-file)
  - [3.7 移位寄存器（Shift Register）](#37-移位寄存器shift-register)
  - [3.8 同步计数器（Counter）](#38-同步计数器counter)
  - [3.9 边沿检测器（Edge Detector）](#39-边沿检测器edge-detector)
  - [3.10 两级触发器同步器（2-FF Synchronizer）](#310-两级触发器同步器2-ff-synchronizer)
  - [3.11 有限状态机（FSM）](#311-有限状态机fsm)
  - [3.12 时钟分频器（Clock Divider）](#312-时钟分频器clock-divider)
  - [3.13 轮询仲裁器（Round-Robin Arbiter）](#313-轮询仲裁器round-robin-arbiter)
  - [3.14 同步FIFO（Synchronous FIFO）](#314-同步fifosynchronous-fifo)
  - [3.15 异步FIFO（Asynchronous FIFO）](#315-异步fifoasynchronous-fifo)

---

## 一、逻辑门与逻辑代数

### 1.1 二值逻辑与基本逻辑门（Logic Gates）

#### 基本概念

- **二值逻辑与正负逻辑** ：数字电路中逻辑变量仅取`0`和`1`两个值，表示两种互斥逻辑状态。约定高电平表示`1`、低电平表示`0`称为 **正逻辑** ；反之称为 **负逻辑** 。无特殊说明时默认采用正逻辑。
- **逻辑函数与真值表** ：若输出变量 $Y$ 的取值唯一取决于 $n$ 个输入变量 $(A_1, A_2, \dots, A_n)$ 的取值组合，则称 $Y = F(A_1, A_2, \dots, A_n)$ 为逻辑函数。列举全部 $2^n$ 种输入组合及其对应输出值的表格称为 **真值表（Truth Table）** 。

#### 常用逻辑门与功能完备集

| 逻辑门         | 逻辑表达式                                         | 逻辑功能摘要                   | 2输入真值表（ $AB$ = `00, 01, 10, 11` ） |
| :------------- | :------------------------------------------------- | :----------------------------- | :------------------------------------------- |
| 与门（AND）    | $Y = A \cdot B$                                  | 全`1`出`1`，有`0`出`0` | `0, 0, 0, 1`                               |
| 或门（OR）     | $Y = A + B$                                      | 有`1`出`1`，全`0`出`0` | `0, 1, 1, 1`                               |
| 非门（NOT）    | $Y = \overline{A}$                               | 输入取反                       | `A=0 -> 1`，`A=1 -> 0`                   |
| 与非门（NAND） | $Y = \overline{A \cdot B}$                       | 全`1`出`0`，有`0`出`1` | `1, 1, 1, 0`                               |
| 或非门（NOR）  | $Y = \overline{A + B}$                           | 全`0`出`1`，有`1`出`0` | `1, 0, 0, 0`                               |
| 异或门（XOR）  | $Y = A \oplus B = \overline{A}B + A\overline{B}$ | 相异出`1`，相同出`0`       | `0, 1, 1, 0`                               |
| 同或门（XNOR） | $Y = A \odot B = AB + \overline{A}\overline{B}$  | 相同出`1`，相异出`0`       | `1, 0, 0, 1`                               |

此外，**三态门（Tri-state Buffer）** 在普通输出`0`、`1`之外增加了 **高阻态（`Z`）** ：使能有效时正常传输数据，使能无效时输出端与总线电气隔离，常用于多驱动源共享总线结构。

**功能完备集（Functional Completeness）** ：能实现任意逻辑函数的逻辑门集合称为功能完备集。`{AND, OR, NOT}`、`{NAND}` 和 `{NOR}` 均为功能完备集。

- 仅用 **与非门（NAND）** 实现基本运算：

```math
\overline{A} = \overline{A \cdot A}, \quad A \cdot B = \overline{\overline{A \cdot B}}, \quad A + B = \overline{\overline{A} \cdot \overline{B}}
```

- 仅用 **或非门（NOR）** 实现基本运算：

```math
\overline{A} = \overline{A + A}, \quad A + B = \overline{\overline{A + B}}, \quad A \cdot B = \overline{\overline{A} + \overline{B}}
```

**异或与同或常用公式** ：

```math
A \oplus 0 = A, \quad A \oplus 1 = \overline{A}, \quad A \oplus A = 0, \quad A \oplus \overline{A} = 1
```

```math
A \oplus B = B \oplus A, \quad (A \oplus B) \oplus C = A \oplus (B \oplus C)
```

```math
\overline{A \oplus B} = A \odot B = \overline{A} \oplus B = A \oplus \overline{B}
```

多变量推广：当变量个数为 **奇数** 时，连续异或与连续同或等价（如 $A \oplus B \oplus C = A \odot B \odot C$ ）；当变量个数为 **偶数** 时，二者互为反函数。

### 1.2 逻辑代数的基本定律与规则（Boolean Algebra）

#### 基本公理与常用公式

逻辑代数中运算优先级由高到低依次为：**括号 > 非（ $\overline{\cdot}$ ） > 与（ $\cdot$ ） > 或（ $+$ ）** 。

| 定律名称             | 公式（与/或对偶形式）                                                                                                |
| :------------------- | :------------------------------------------------------------------------------------------------------------------- |
| 0-1律                | $A + 0 = A, \quad A \cdot 1 = A, \quad A + 1 = 1, \quad A \cdot 0 = 0$                                             |
| 幂等律（重叠律）     | $A + A = A, \quad A \cdot A = A$                                                                                   |
| 互补律               | $A + \overline{A} = 1, \quad A \cdot \overline{A} = 0$                                                             |
| 还原律（双重否定律） | $\overline{\overline{A}} = A$                                                                                      |
| 交换律               | $A + B = B + A, \quad A \cdot B = B \cdot A$                                                                       |
| 结合律               | $(A + B) + C = A + (B + C), \quad (A \cdot B) \cdot C = A \cdot (B \cdot C)$                                       |
| 分配律               | $A(B + C) = AB + AC, \quad A + BC = (A + B)(A + C)$                                                                |
| 德摩根定理（反演律） | $\overline{A + B} = \overline{A} \cdot \overline{B}, \quad \overline{A \cdot B} = \overline{A} + \overline{B}$     |
| 吸收律               | $A + AB = A, \quad A(A + B) = A, \quad A + \overline{A}B = A + B, \quad A(\overline{A} + B) = AB$                  |
| 冗余律（共识定理）   | $AB + \overline{A}C + BC = AB + \overline{A}C, \quad (A + B)(\overline{A} + C)(B + C) = (A + B)(\overline{A} + C)$ |

德摩根定理可推广至任意 $n$ 变量形式：

```math
\overline{A_1 + A_2 + \dots + A_n} = \overline{A_1} \cdot \overline{A_2} \cdots \overline{A_n}, \quad \overline{A_1 \cdot A_2 \cdots A_n} = \overline{A_1} + \overline{A_2} + \dots + \overline{A_n}
```

#### 逻辑代数的三条重要规则

1. **代入规则** ：在任一逻辑等式中，将某一逻辑变量 $A$ 在等式两侧所有出现位置同时替换为同一逻辑函数 $G$ ，等式仍然成立。
2. **反演规则（求反函数 $\overline{Y}$ ）** ：将表达式 $Y$ 中所有运算符“ $\cdot$ ”与“ $+$ ”互换、常量`0`与`1`互换、原变量与反变量互换，即可得到 $\overline{Y}$ 。变换时需遵守：
   - 保持原表达式的运算优先级（必要时加括号，避免先与后或次序错乱）；
   - 不属于单个变量的长非号（覆盖多个变量的非号）保持不变。
3. **对偶规则（求对偶式 $Y^D$ ）** ：将表达式 $Y$ 中所有“ $\cdot$ ”与“ $+$ ”互换、常量`0`与`1`互换，变量本身保持不变，得到对偶式 $Y^D$ 。若两逻辑式相等 $F_1 = F_2$ ，则它们的对偶式也必相等 $F_1^D = F_2^D$ 。

### 1.3 逻辑函数的标准形式（Canonical Forms）

#### 最小项与最大项

逻辑函数常见表示方法包括 **真值表、逻辑表达式、逻辑图、波形图、卡诺图** 五种，彼此等价且可相互转换。

对于 $n$ 个逻辑变量 $(A_{n-1}, \dots, A_1, A_0)$ ，共有 $2^n$ 种取值组合，编号为 $i \in \{0, 1, \dots, 2^n - 1\}$ ：

- **最小项（Minterm，$m_i$ ）** ：包含全部 $n$ 个变量的乘积项，每个变量以原变量或反变量形式恰好出现一次。编码规则为：编号 $i$ 的二进制位为`1`对应原变量、为`0`对应反变量（例如3变量中 $m_5 = A\overline{B}C$ ，因 $5 = (101)_2$ ）。仅在编号为 $i$ 的输入组合下 $m_i = 1$ 。
- **最大项（Maxterm，$M_i$ ）** ：包含全部 $n$ 个变量的求和项，每个变量以原变量或反变量形式恰好出现一次。编码规则与最小项相反：二进制位为`0`对应原变量、为`1`对应反变量（例如 $M_5 = \overline{A} + B + \overline{C}$ ）。仅在编号为 $i$ 的输入组合下 $M_i = 0$ 。

最小项与最大项满足如下核心性质：

```math
m_i \cdot m_j = 0 \ (i \ne j), \quad \sum_{i=0}^{2^n-1} m_i = 1
```

```math
M_i + M_j = 1 \ (i \ne j), \quad \prod_{i=0}^{2^n-1} M_i = 0
```

```math
M_i = \overline{m_i}, \quad m_i = \overline{M_i}
```

此外，**逻辑相邻性** 是化简的基础：若两个最小项仅有1个变量互为反变量（其余变量完全相同），二者相加即可消去该变量（如 $ABC + AB\overline{C} = AB$ ）。

#### 标准与或式（SOP）、标准或与式（POS）与香农展开

任意逻辑函数均可唯一表示为最小项之和或最大项之积：

- **标准与或式（最小项之和，Canonical SOP）** ：取真值表中输出为`1`的全体最小项相或：

```math
F(A_{n-1}, \dots, A_0) = \sum m(i_1, i_2, \dots, i_k)
```

- **标准或与式（最大项之积，Canonical POS）** ：取真值表中输出为`0`的全体最大项相与：

```math
F(A_{n-1}, \dots, A_0) = \prod M(j_1, j_2, \dots, j_{2^n - k})
```

两种标准式的下标集合互为全集 $\{0, 1, \dots, 2^n - 1\}$ 中的补集，且反函数满足：

```math
\overline{F} = \sum m(j_1, \dots, j_{2^n - k}) = \prod M(i_1, \dots, i_k)
```

**香农展开定理（Shannon's Expansion Theorem）** ：可将任意 $n$ 变量逻辑函数按某一变量 $A$ 递归分解为两个 $n-1$ 变量子函数，这是多路选择器实现任意逻辑函数和逻辑综合分解的理论基础：

```math
F(A, B, \dots) = A \cdot F(1, B, \dots) + \overline{A} \cdot F(0, B, \dots)
```

其对偶形式为：

```math
F(A, B, \dots) = \bigl(A + F(0, B, \dots)\bigr) \cdot \bigl(\overline{A} + F(1, B, \dots)\bigr)
```

### 1.4 逻辑函数的化简方法（Logic Minimization）

#### 代数化简法

代数化简法直接利用逻辑代数定律消去多余乘积项和多余因子，常用技巧包括：

- **并项法** ：利用 $AB + A\overline{B} = A$ 合并相邻项。
- **吸收法** ：利用 $A + AB = A$ 消去多余乘积项。
- **消因子法** ：利用 $A + \overline{A}B = A + B$ 消去多余因子。
- **消项法** ：利用共识定理 $AB + \overline{A}C + BC = AB + \overline{A}C$ 消去冗余项。
- **配项法** ：利用 $A + A = A$ 或 $A + \overline{A} = 1$ 适当拆项、添项以创造并项或吸收条件。

得到最简与或式后，对表达式做两次取反并应用德摩根定理即可直接转换为 **与非-与非式** ；同理，最简或与式可直接转换为 **或非-或非式** 。

#### 卡诺图化简法（Karnaugh Map）

- **基本原理** ：卡诺图将 $n$ 变量的 $2^n$ 个最小项按 **格雷码** 顺序排列为二维方格阵列（如 `00, 01, 11, 10` ），保证几何上相邻（包括上下边界、左右边界首尾卷绕相邻）的两个方格在逻辑上仅相差1个变量。通常适用于 $n \le 4$ （最多至5~6变量）的手工化简。
- **合并画圈原则** ：

  1. 每个包围圈内只能包含`1`（或无关项），且方格总数必须为 $2^k$ （ $k = 0, 1, 2, \dots$ ），对应消去 $k$ 个变量、保留 $n - k$ 个变量。
  2. 圈应尽可能大（乘积项因子最少），圈数应尽可能少（乘积项总数最少）。
  3. 优先圈出 **实质质蕴含项（Essential Prime Implicant）** ——即包含仅能被唯一最大圈覆盖的`1`格的圈。
  4. 每个圈必须至少覆盖一个未被其他圈覆盖的`1`格，最终覆盖所有`1`格，避免引入冗余项。
  5. 若要求最简或与式，只需对卡诺图中的`0`格按同样规则画圈写出 $\overline{F}$ 的最简与或式，再取反即得 $F$ 的最简或与式。
- **含无关项（Don't Care，$d$ 或 $\times$ ）的化简** ：当某些输入组合在物理约束下不可能出现或输出值不关心时，记作无关项 $d$ 。画圈时无关项可灵活视作`1`（用于扩大包围圈）或`0`（不必刻意覆盖），从而得到更简表达式：

```math
F = \sum m(\dots) + \sum d(\dots)
```

- **列表化简法（Quine-McCluskey 法）** ：当变量数较多（ $n > 5$ ）时，卡诺图不再直观，工程与EDA工具可采用列表法或启发式算法（如 Espresso）。Q-M法先按最小项二进制中`1`的个数分组逐级合并找出全部质蕴含项，再通过质蕴含项覆盖表选出覆盖所有最小项的最少集合。

---

## 二、组合逻辑电路

### 2.1 组合逻辑电路的基本概念、分析与设计

#### 基本概念与数学描述

**组合逻辑电路（Combinational Logic Circuit）** 是指任意时刻的输出状态 **仅取决于该时刻的输入状态** ，而与电路过去的输入和历史状态无关的数字电路。结构上由逻辑门直接互连而成，**不含存储元件，也不存在从输出到输入的反馈回路** 。

设输入向量为 $\mathbf{X} = (X_1, X_2, \dots, X_n)$ ，输出向量为 $\mathbf{Y} = (Y_1, Y_2, \dots, Y_m)$ ，其静态逻辑关系可表示为：

```math
\mathbf{Y} = F(\mathbf{X})
```

#### 分析与设计步骤

- **组合逻辑分析步骤** （电路图 $\to$ 逻辑功能）：
  1. 由输入端到输出端逐级写出各级逻辑门的逻辑表达式，最终得到各输出端关于输入变量的表达式；
  2. 利用代数法或卡诺图对表达式化简或化为标准形式；
  3. 列出真值表，归纳并准确描述电路的逻辑功能。
- **组合逻辑设计步骤** （功能需求 $\to$ 电路实现）：
  1. 逻辑抽象：明确输入、输出变量并分配逻辑电平含义；
  2. 列出真值表（标注约束无关项）；
  3. 化简各输出逻辑函数，必要时利用多输出公共乘积项共享硬件资源；
  4. 根据工艺或器件要求转换为目标门形式（如全与非门、或非门，或用MUX/译码器等中规模模块实现）；
  5. 绘制逻辑图或编写可综合 Verilog 代码，并检查是否存在竞争-冒险与锁存器推断风险。
- **Verilog 组合逻辑设计规范** ：
  - 连续赋值使用`assign`；过程块使用`always @(*)`并严格采用 **阻塞赋值`=`** 。
  - 过程块内所有`if-else`和`case`分支必须覆盖输入全部取值（或在块首赋默认值、添加`default`分支），防止综合出非预期的锁存器（Latch）。

### 2.2 竞争-冒险现象与消除方法（Race & Hazard）

#### 组合逻辑时序路径公式

由于每个逻辑门均存在传输延迟，多级组合逻辑的整体延迟由所有输入到输出路径中的极值决定：

- **关键路径（Critical Path）传播延迟** $t_{pd,\text{comb}}$ ：决定输出最晚何时稳定，制约系统最高时钟频率：

```math
t_{pd,\text{comb}} = \max_{\text{all paths}} \sum_{i \in \text{path}} t_{pd,i}
```

- **最短路径（Short Path）污染延迟** $t_{cd,\text{comb}}$ ：决定输出最早何时开始变化，关系到后级触发器的保持时间满足与否：

```math
t_{cd,\text{comb}} = \min_{\text{all paths}} \sum_{i \in \text{path}} t_{cd,i}
```

#### 竞争与冒险的成因、分类及消除

- **竞争（Race）** ：在组合逻辑电路中，某一输入信号经由不同延迟的多条路径同时到达同一逻辑门输入端的现象称为竞争。
- **冒险（Hazard）** ：因竞争引起逻辑门输出在稳态值之外产生短暂错误尖脉冲（毛刺，Glitch）的现象称为冒险。按表现形式分为三类：
  - **静态 1 型冒险** ：输出理论应恒为`1`，却出现短暂的负向毛刺（`1 -> 0 -> 1`），典型代数形态为 $Y = A + \overline{A}$ 。
  - **静态 0 型冒险** ：输出理论应恒为`0`，却出现短暂的正向毛刺（`0 -> 1 -> 0`），典型代数形态为 $Y = A \cdot \overline{A}$ 。
  - **动态冒险** ：输出理论只跳变一次（`0 -> 1`或`1 -> 0`），却发生多次振荡（如`0 -> 1 -> 0 -> 1`），通常出现在具有3条以上不同延迟路径的多级电路中。
- **判别方法** ：
  - **代数法** ：固定除单个变化变量 $A$ 外的其余变量，若函数可化简为 $A + \overline{A}$ （存在静态1型冒险）或 $A \cdot \overline{A}$ （存在静态0型冒险），则电路在该输入切换条件下存在冒险。
  - **卡诺图法** ：若卡诺图中有两个相邻的`1`格（对SOP）或`0`格（对POS）分属不同包围圈且没有第三个包围圈同时涵盖这对相邻方格（即两圈“相切”），则在这两格之间切换时存在静态冒险。
- **消除方法** ：
  1. **增加冗余项** ：依据共识定理在卡诺图相切位置补加冗余包围圈（例如将 $Y = AB + \overline{A}C$ 补为 $Y = AB + \overline{A}C + BC$ ），从逻辑上消除单变量跳变引起的静态冒险。
  2. **修改逻辑设计** ：通过重排电路结构消除互补信号路径延迟差。
  3. **引入选通脉冲（Strobe）或滤波** ：在输出端加滤波电容吸收窄毛刺，或在输入变化稳定后再打开选通门采样。
  4. **同步寄存打拍** ：在同步时序系统中，组合逻辑输出送入触发器采样；只要满足建立时间约束，毛刺会在时钟有效沿到来前消失，不会传递至下一级（注意：带毛刺的组合逻辑绝对不可直接用作异步复位信号或时钟信号）。

### 2.3 多路选择器（MUX）

#### 基本原理

**多路选择器** 根据 $n$ 位选择信号`sel`，从 $2^n$ 路输入数据中选通唯一一路送至输出端，其逻辑函数为：

```math
Y = \sum_{i=0}^{2^n-1} m_i \cdot D_i
```

其中 $m_i$ 为选择信号`sel`对应的最小项。结合香农展开定理，多路选择器还可作为通用组合逻辑发生器：一个 $2^n$ 选1 MUX 可直接实现任意 $n$ 变量逻辑函数（数据端接`0`/`1`），若将第 $n+1$ 个变量及其反变量引入数据端，更可实现任意 $n+1$ 变量逻辑函数。设计中需覆盖`sel`的全部取值（含`default`分支），以避免组合逻辑中综合出不必要的锁存器。

#### Verilog实现

```verilog
module mux4to1 #(
    parameter WIDTH = 8
) (
    input  wire [WIDTH-1:0] d0,
    input  wire [WIDTH-1:0] d1,
    input  wire [WIDTH-1:0] d2,
    input  wire [WIDTH-1:0] d3,
    input  wire [1:0]       sel,
    output reg  [WIDTH-1:0] y
);
    always @(*) begin
        case (sel)
            2'b00:   y = d0;
            2'b01:   y = d1;
            2'b10:   y = d2;
            2'b11:   y = d3;
            default: y = {WIDTH{1'b0}};
        endcase
    end
endmodule
```

### 2.4 译码器（Decoder）

#### 基本原理

**译码器** 将 $n$ 位二进制编码映射为 $2^n$ 位独热码（one-hot）输出。当使能端`en`有效时，仅有与输入二进制值对应的那一位输出为`1`，其余位为`0`；使能无效时全部输出`0`：

```math
Y_i = \text{en} \cdot m_i \quad (i = 0, 1, \dots, 2^n - 1)
```

由于 $n$ 线至 $2^n$ 线译码器一次性产生全部 $2^n$ 个最小项，配合外部或门（或低有效译码器配与非门）即可实现任意 $n$ 变量组合逻辑函数 $F = \sum m_i$ 。译码器也广泛用于存储器地址译码与片选控制。

#### Verilog实现

```verilog
module decoder_3to8 (
    input  wire       en,
    input  wire [2:0] in,
    output reg  [7:0] out
);
    always @(*) begin
        if (!en) begin
            out = 8'b0000_0000;
        end else begin
            case (in)
                3'd0:    out = 8'b0000_0001;
                3'd1:    out = 8'b0000_0010;
                3'd2:    out = 8'b0000_0100;
                3'd3:    out = 8'b0000_1000;
                3'd4:    out = 8'b0001_0000;
                3'd5:    out = 8'b0010_0000;
                3'd6:    out = 8'b0100_0000;
                3'd7:    out = 8'b1000_0000;
                default: out = 8'b0000_0000;
            endcase
        end
    end
endmodule
```

### 2.5 优先编码器（Priority Encoder）

#### 基本原理

**编码器** 执行译码器的逆操作，将 $2^n$ 路互斥请求压缩为 $n$ 位二进制编号；普通二进制编码器要求任意时刻仅允许一路输入有效。**优先编码器** 允许多个输入同时为`1`，并仅响应优先级最高的一位（下面以高位优先为例）。由于输入全`0`与第0位有效对应的编码均为`0`，需额外输出有效标志`valid`（ $\text{valid} = \bigvee_{i=0}^{2^n-1} \text{in}[i]$ ）加以区分。

#### Verilog实现

```verilog
module priority_encoder_8to3 (
    input  wire [7:0] in,
    output reg  [2:0] code,
    output reg        valid
);
    always @(*) begin
        valid = 1'b1;
        if      (in[7]) code = 3'd7;
        else if (in[6]) code = 3'd6;
        else if (in[5]) code = 3'd5;
        else if (in[4]) code = 3'd4;
        else if (in[3]) code = 3'd3;
        else if (in[2]) code = 3'd2;
        else if (in[1]) code = 3'd1;
        else if (in[0]) code = 3'd0;
        else begin
            code  = 3'd0;
            valid = 1'b0;
        end
    end
endmodule
```

### 2.6 半加器与全加器（Half Adder & Full Adder）

#### 基本原理

- **半加器** ：实现2个1比特二进制数相加，不考虑低位进位，逻辑关系为：

```math
S = A \oplus B, \quad C_{out} = A \cdot B
```

- **全加器** ：在半加器基础上加入低位进位 $C_{in}$ ，可由2个半加器加1个或门构成，逻辑关系为：

```math
S = A \oplus B \oplus C_{in}, \quad C_{out} = (A \cdot B) + C_{in} \cdot (A \oplus B) = AB + AC_{in} + BC_{in}
```

#### Verilog实现

```verilog
module half_adder (
    input  wire a,
    input  wire b,
    output wire sum,
    output wire cout
);
    assign sum  = a ^ b;
    assign cout = a & b;
endmodule

module full_adder (
    input  wire a,
    input  wire b,
    input  wire cin,
    output wire sum,
    output wire cout
);
    assign sum  = a ^ b ^ cin;
    assign cout = (a & b) | (cin & (a ^ b));
endmodule
```

### 2.7 行波进位加法器（RCA）与超前进位加法器（CLA）

#### 基本原理

- **行波进位加法器（RCA）** ：将 $N$ 个全加器串行级联，低位进位逐级传向高位。结构简单、面积小，但进位关键路径延迟随位宽呈 $O(N)$ 线性增长。
- **超前进位加法器（CLA）** ：为每一位定义进位生成信号 $G_i = A_i \cdot B_i$ 与进位传播信号 $P_i = A_i \oplus B_i$ ，则进位递推式 $C_{i+1} = G_i + P_i C_i$ 可并行展开为仅依赖 $G$ 、 $P$ 和 $C_0$ 的两级组合表达式：

```math
\begin{aligned}
C_1 &= G_0 + P_0 C_0 \\
C_2 &= G_1 + P_1 G_0 + P_1 P_0 C_0 \\
C_3 &= G_2 + P_2 G_1 + P_2 P_1 G_0 + P_2 P_1 P_0 C_0 \\
C_4 &= G_3 + P_3 G_2 + P_3 P_2 G_1 + P_3 P_2 P_1 G_0 + P_3 P_2 P_1 P_0 C_0
\end{aligned}
```

最终各位和为 $S_i = P_i \oplus C_i$ 。对于更宽位宽，因单级扇入受限，可定义4位块级成组生成与成组传播信号 $G^{\ast} = G_3 + P_3 G_2 + P_3 P_2 G_1 + P_3 P_2 P_1 G_0$ 、 $P^{\ast} = P_3 P_2 P_1 P_0$ （满足 $C_4 = G^{\ast} + P^{\ast} C_0$ ），构建多级树状 CLA，将延迟压缩至 $O(\log N)$ 。

#### Verilog实现

```verilog
module rca #(
    parameter WIDTH = 4
) (
    input  wire [WIDTH-1:0] a,
    input  wire [WIDTH-1:0] b,
    input  wire             cin,
    output wire [WIDTH-1:0] sum,
    output wire             cout
);
    wire [WIDTH:0] c;

    assign c[0] = cin;
    assign cout = c[WIDTH];

    genvar i;
    generate
        for (i = 0; i < WIDTH; i = i + 1) begin : gen_fa
            full_adder u_fa (
                .a    (a[i]),
                .b    (b[i]),
                .cin  (c[i]),
                .sum  (sum[i]),
                .cout (c[i+1])
            );
        end
    endgenerate
endmodule

module cla_4bit (
    input  wire [3:0] a,
    input  wire [3:0] b,
    input  wire       cin,
    output wire [3:0] sum,
    output wire       cout
);
    wire [3:0] g;
    wire [3:0] p;
    wire       c1, c2, c3, c4;

    assign g = a & b;
    assign p = a ^ b;

    assign c1 = g[0] | (p[0] & cin);
    assign c2 = g[1] | (p[1] & g[0]) | (p[1] & p[0] & cin);
    assign c3 = g[2] | (p[2] & g[1]) | (p[2] & p[1] & g[0]) | (p[2] & p[1] & p[0] & cin);
    assign c4 = g[3] | (p[3] & g[2]) | (p[3] & p[2] & g[1]) | (p[3] & p[2] & p[1] & g[0])
                     | (p[3] & p[2] & p[1] & p[0] & cin);

    assign sum  = p ^ {c3, c2, c1, cin};
    assign cout = c4;
endmodule
```

### 2.8 数值比较器（Comparator）

#### 基本原理

**数值比较器** 比较两个 $N$ 位无符号二进制数 $A$ 、 $B$ 的大小，输出大于（`gt`）、等于（`eq`）和小于（`lt`）三个互斥标志。硬件上从最高位向最低位逐位判别：高位不同即决定大小，高位相等则继续比较次高位；全部位均相等时`eq`有效。记第 $i$ 位同或相等信号为 $E_i = A_i \odot B_i$ ，则逻辑表达式为：

```math
E = \prod_{i=0}^{N-1} E_i, \quad G = \sum_{i=0}^{N-1} \left( A_i \overline{B_i} \prod_{k=i+1}^{N-1} E_k \right), \quad L = \overline{G + E}
```

#### Verilog实现

```verilog
module comparator #(
    parameter WIDTH = 8
) (
    input  wire [WIDTH-1:0] a,
    input  wire [WIDTH-1:0] b,
    output wire             gt,
    output wire             eq,
    output wire             lt
);
    assign gt = (a > b);
    assign eq = (a == b);
    assign lt = (a < b);
endmodule
```

### 2.9 桶形移位器（Barrel Shifter）

#### 基本原理

**桶形移位器** 由 $m = \log_2 N$ 级2选1多路选择器阵列级联而成，将移位量表示为二进制权重之和：

```math
\text{shamt} = \sum_{k=0}^{m-1} \text{shamt}[k] \cdot 2^k
```

第 $k$ 级根据`shamt[k]`决定是否执行 $2^k$ 位移动，从而在单周期 $O(\log N)$ 级组合逻辑内完成任意位移量的逻辑左移（SLL）、逻辑右移（SRL）或算术右移（SRA，右移高位补符号位）。

#### Verilog实现

```verilog
module barrel_shifter_8bit (
    input  wire [7:0] data_in,
    input  wire [2:0] shamt,
    input  wire [1:0] mode, // 2'b00: SLL, 2'b01: SRL, 2'b10: SRA
    output reg  [7:0] data_out
);
    wire       fill;
    wire [7:0] sll_s0, sll_s1, sll_s2;
    wire [7:0] sr_s0,  sr_s1,  sr_s2;

    assign fill = (mode == 2'b10) ? data_in[7] : 1'b0;

    // 逻辑左移三级MUX：移1位、2位、4位
    assign sll_s0 = shamt[0] ? {data_in[6:0], 1'b0} : data_in;
    assign sll_s1 = shamt[1] ? {sll_s0[5:0], 2'b0}  : sll_s0;
    assign sll_s2 = shamt[2] ? {sll_s1[3:0], 4'b0}  : sll_s1;

    // 逻辑/算术右移三级MUX：移1位、2位、4位
    assign sr_s0 = shamt[0] ? {fill, data_in[7:1]}     : data_in;
    assign sr_s1 = shamt[1] ? {{2{fill}}, sr_s0[7:2]}  : sr_s0;
    assign sr_s2 = shamt[2] ? {{4{fill}}, sr_s1[7:4]}  : sr_s1;

    always @(*) begin
        case (mode)
            2'b00:        data_out = sll_s2;
            2'b01, 2'b10: data_out = sr_s2;
            default:      data_out = data_in;
        endcase
    end
endmodule
```

### 2.10 奇偶校验器（Parity Generator / Checker）

#### 基本原理

**奇偶校验器** 利用按位异或统计数据中`1`的个数奇偶性，用于检测奇数个比特（典型为单比特）的传输或存储错误（无法纠错，也不能检测偶数比特错误）：

- **偶校验位** ：附带校验位后总`1`数为偶数，即：

```math
P_{even} = \bigoplus_{i=0}^{W-1} D_i
```

- **奇校验位** ：附带校验位后总`1`数为奇数，即：

```math
P_{odd} = \overline{\bigoplus_{i=0}^{W-1} D_i}
```

接收端对数据位与校验位整体再做一次按位异或即可校验是否发生奇数位翻转。

#### Verilog实现

```verilog
module parity_gen #(
    parameter WIDTH = 8
) (
    input  wire [WIDTH-1:0] data,
    output wire             even_parity,
    output wire             odd_parity
);
    assign even_parity = ^data;
    assign odd_parity  = ~(^data);
endmodule
```

### 2.11 二进制码与格雷码转换器（Binary-Gray Converter）

#### 基本原理

**二进制码与格雷码转换器** 用于在自然二进制码与格雷码之间互转。格雷码是单位距离码，任意相邻数值之间仅翻转1比特，常用于跨时钟域传输指针以消除多比特同时翻转导致的采错风险：

- **二进制转格雷码** ：最高位保持不变，其余各位与更高一位异或（整体可写为 $G = B \oplus (B \gg 1)$ ）：

```math
G_{W-1} = B_{W-1}, \quad G_i = B_{i+1} \oplus B_i \ (0 \le i \le W-2)
```

- **格雷码转二进制** ：最高位保持不变，其余各位满足 $B_i = B_{i+1} \oplus G_i$ ，展开后等价于高位前缀异或：

```math
B_i = \bigoplus_{k=i}^{W-1} G_k
```

#### Verilog实现

```verilog
module bin2gray #(
    parameter WIDTH = 4
) (
    input  wire [WIDTH-1:0] bin,
    output wire [WIDTH-1:0] gray
);
    assign gray = bin ^ (bin >> 1);
endmodule

module gray2bin #(
    parameter WIDTH = 4
) (
    input  wire [WIDTH-1:0] gray,
    output wire [WIDTH-1:0] bin
);
    genvar i;
    generate
        for (i = 0; i < WIDTH; i = i + 1) begin : gen_g2b
            assign bin[i] = ^gray[WIDTH-1:i];
        end
    endgenerate
endmodule
```

### 2.12 算术逻辑单元（ALU）

#### 基本原理

**算术逻辑单元（ALU）** 根据操作码`op`对两路操作数执行算术运算（加、减、有符号比较）及按位逻辑/移位运算，并生成零标志`zero`、进位`cout`及有符号溢出标志`overflow`：

- **补码减法** ：利用补码性质将减法转为加法实现，即 $A - B = A + \overline{B} + 1$ 。
- **有符号溢出判别** ：对 $W$ 位补码加减法，溢出标志等于符号位进位输入与进位输出之异或 $V = C_{W-1} \oplus C_W$ ，等价于符号位判别式：
  - 加法溢出（两操作数同号而结果异号）： $V_{add} = A_{W-1} B_{W-1} \overline{R_{W-1}} + \overline{A_{W-1}} \overline{B_{W-1}} R_{W-1}$ 。
  - 减法溢出（两操作数异号且结果与被减数异号）： $V_{sub} = A_{W-1} \overline{B_{W-1}} \overline{R_{W-1}} + \overline{A_{W-1}} B_{W-1} R_{W-1}$ 。

#### Verilog实现

```verilog
module alu #(
    parameter WIDTH = 32
) (
    input  wire [WIDTH-1:0] a,
    input  wire [WIDTH-1:0] b,
    input  wire [2:0]       op,
    output reg  [WIDTH-1:0] result,
    output reg              cout,
    output reg              overflow,
    output wire             zero
);
    localparam [2:0] OP_ADD = 3'b000,
                     OP_SUB = 3'b001,
                     OP_AND = 3'b010,
                     OP_OR  = 3'b011,
                     OP_XOR = 3'b100,
                     OP_SLL = 3'b101,
                     OP_SRL = 3'b110,
                     OP_SLT = 3'b111;

    wire [WIDTH:0] add_res = {1'b0, a} + {1'b0, b};
    wire [WIDTH:0] sub_res = {1'b0, a} + {1'b0, ~b} + {{WIDTH{1'b0}}, 1'b1};

    always @(*) begin
        result   = {WIDTH{1'b0}};
        cout     = 1'b0;
        overflow = 1'b0;
        case (op)
            OP_ADD: begin
                result   = add_res[WIDTH-1:0];
                cout     = add_res[WIDTH];
                overflow = (a[WIDTH-1] == b[WIDTH-1]) && (result[WIDTH-1] != a[WIDTH-1]);
            end
            OP_SUB: begin
                result   = sub_res[WIDTH-1:0];
                cout     = sub_res[WIDTH];
                overflow = (a[WIDTH-1] != b[WIDTH-1]) && (result[WIDTH-1] != a[WIDTH-1]);
            end
            OP_AND: result = a & b;
            OP_OR:  result = a | b;
            OP_XOR: result = a ^ b;
            OP_SLL: result = a << b[4:0];
            OP_SRL: result = a >> b[4:0];
            OP_SLT: result = ($signed(a) < $signed(b)) ? {{(WIDTH-1){1'b0}}, 1'b1} : {WIDTH{1'b0}};
            default: result = {WIDTH{1'b0}};
        endcase
    end

    assign zero = (result == {WIDTH{1'b0}});
endmodule
```

### 2.13 固定优先级仲裁器（Fixed-Priority Arbiter）

#### 基本原理

**固定优先级仲裁器** 从多路并发请求`req`中按预设优先序选出唯一一路生成独热授权信号`grant`。若设定最低位`req[0]`优先级最高，利用补码性质：

```math
\text{grant} = \text{req} \ \& \ (\sim\text{req} + 1)
```

`~req + 1`会将最低位`1`以下（含该位）取反后进位恢复该位为`1`、更高位保持取反，与原`req`按位与后恰好仅保留最低有效请求位。

#### Verilog实现

```verilog
module fixed_priority_arbiter #(
    parameter WIDTH = 4
) (
    input  wire [WIDTH-1:0] req,
    output wire [WIDTH-1:0] grant
);
    assign grant = req & (~req + {{(WIDTH-1){1'b0}}, 1'b1});
endmodule
```

---

## 三、时序逻辑电路

### 3.1 时序逻辑电路的基本概念、分析与设计

#### 基本概念与数学模型

**时序逻辑电路（Sequential Logic Circuit）** 是指任意时刻的输出不仅取决于 **当前输入** ，还取决于 **电路的历史状态（现态）** 的数字电路。结构上由 **组合逻辑电路** 和 **存储电路（触发器/锁存器）** 通过反馈回路共同构成。

记输入向量为 $\mathbf{X}$ 、现态向量为 $\mathbf{Q}^n$ 、次态向量为 $\mathbf{Q}^{n+1}$ 、存储单元激励（驱动）向量为 $\mathbf{Z}$ 、输出向量为 $\mathbf{Y}$ ，时序电路由三个核心方程完整刻画：

- **驱动方程（激励方程）** ： $\mathbf{Z} = H(\mathbf{X}, \mathbf{Q}^n)$
- **状态方程（次态方程）** ：将驱动方程代入各触发器的特性方程得到：

```math
\mathbf{Q}^{n+1} = G(\mathbf{X}, \mathbf{Q}^n)
```

- **输出方程** ：按输出依赖关系划分为两类经典模型：

  - **Mealy 型** ： $\mathbf{Y} = F(\mathbf{X}, \mathbf{Q}^n)$ ，输出同时依赖现态与当前输入，响应快但易受输入毛刺直接穿透影响。
  - **Moore 型** ： $\mathbf{Y} = F(\mathbf{Q}^n)$ ，输出仅依赖现态，输出同步稳定但往往需要更多状态数。

#### 同步与异步时序电路及分析设计步骤

- **同步时序电路** ：所有触发器由统一时钟驱动，状态仅在时钟有效沿统一跳变，易于进行静态时序分析（STA），是现代数字集成电路的主流架构。
- **异步时序电路** ：无统一时钟或触发器时钟由前级输出驱动（如异步行波计数器），各级延迟逐级累积且易产生竞争错误。
- **同步时序电路分析步骤** ：
  1. 写出各触发器的驱动方程与电路输出方程；
  2. 将驱动方程代入触发器特性方程，得到状态方程 $\mathbf{Q}^{n+1}$ ；
  3. 列出状态转换表、画出状态转换图与时序波形图；
  4. 归纳逻辑功能，并检查 **自启动能力** （若电路上电或受干扰进入无效状态，经有限个时钟周期能否自动回到有效状态循环）。
- **同步时序电路设计步骤** ：
  1. 逻辑抽象：明确输入/输出含义，建立原始状态转换图或状态表；
  2. 状态化简：合并等价状态（相同输入下输出相同且次态相同/等价），减少状态总数；
  3. 状态分配（状态编码）：若有效状态数为 $M$ ，二进制编码至少需要 $n = \lceil \log_2 M \rceil$ 个触发器；常见编码方式包括 **二进制码** （触发器最少）、**格雷码** （相邻状态仅1位翻转，降低翻转功耗与毛刺）和 **独热码（One-hot）** （每个状态用1个触发器，次态与输出译码逻辑最简单，适合FPGA等触发器丰富的架构）；
  4. 选定触发器类型，根据激励表求出各触发器驱动方程与输出方程；
  5. 检查自启动能力（若不能自启动，需修改无效状态的次态指向或增设复位/置位逻辑）；
  6. 绘制逻辑图或编写可综合 RTL 代码。
- **Verilog 时序逻辑设计规范** ：
  - 时序过程块`always @(posedge clk ...)`中统一使用 **非阻塞赋值`<=`** ，避免仿真顺序依赖与竞争条件。
  - 同一变量不可在多个`always`块中赋值，且组合逻辑与时序逻辑尽量分离编写。

### 3.2 锁存器与触发器原理及特性方程（Latches & Flip-Flops）

#### 锁存器与触发器的区别

- **锁存器（Latch）** ：属于 **电平敏感** 存储元件。在使能端有效期间，输出随输入实时变化（透明态）；使能无效时保持当前值（锁存态）。缺点是在透明期间会将前级毛刺透传至输出，且不利于常规静态时序分析，因此在同步 RTL 设计中通常避免无意推断出锁存器。
- **触发器（Flip-Flop）** ：属于 **边沿敏感** 存储元件（典型由主锁存器与从锁存器反相时钟级联构成）。仅在时钟上升沿（或下降沿）瞬间采样输入并更新输出，其余时间对外隔离，抗干扰能力强，是同步时序电路的核心存储单元。

#### 常见触发器特性方程与激励表

| 触发器类型 | 特性方程 $Q^{n+1}$                                           | 约束条件          | 功能要点                                                             |
| :--------- | :------------------------------------------------------------- | :---------------- | :------------------------------------------------------------------- |
| SR 触发器  | $Q^{n+1} = S + \overline{R}Q^n$                              | $S \cdot R = 0$ | `00`保持、`01`置0、`10`置1、`11`禁止/不定态                  |
| D 触发器   | $Q^{n+1} = D$                                                | 无                | 无约束，次态直接跟随输入 $D$                                       |
| JK 触发器  | $Q^{n+1} = J\overline{Q^n} + \overline{K}Q^n$                | 无                | `00`保持、`01`置0、`10`置1、`11`翻转（ $\overline{Q^n}$ ） |
| T 触发器   | $Q^{n+1} = T \oplus Q^n = T\overline{Q^n} + \overline{T}Q^n$ | 无                | `0`保持、`1`翻转；恒令 $T=1$ 得 $T'$ 触发器（二分频）        |

时序电路设计中由状态跳变 $Q^n \to Q^{n+1}$ 反推驱动输入所需的 **激励表（Excitation Table）** 如下（ $\times$ 表示无关项）：

| 现态 $Q^n$ | 次态 $Q^{n+1}$ | $D$ |   $J$   |   $K$   | $T$ |   $S$   |   $R$   |
| :----------: | :--------------: | :---: | :--------: | :--------: | :---: | :--------: | :--------: |
|    `0`    |      `0`      | `0` |   `0`   | $\times$ | `0` |   `0`   | $\times$ |
|    `0`    |      `1`      | `1` |   `1`   | $\times$ | `1` |   `1`   |   `0`   |
|    `1`    |      `0`      | `0` | $\times$ |   `1`   | `1` |   `0`   |   `1`   |
|    `1`    |      `1`      | `1` | $\times$ |   `0`   | `0` | $\times$ |   `0`   |

- **触发器功能转换公式** （比较目标与已有触发器的特性方程即可得到）：
  - 用 **D 触发器** 实现 JK、T 触发器： $D = J\overline{Q} + \overline{K}Q$ ， $D = T \oplus Q$ 。
  - 用 **JK 触发器** 实现 D、T 触发器： $J = D, \ K = \overline{D}$ ； $J = K = T$ 。

### 3.3 时序分析、亚稳态与跨时钟域基础（STA & CDC）

#### 建立时间、保持时间与最高工作频率公式

在同步数字系统中，考虑由发射触发器（FF1）经组合逻辑到达捕获触发器（FF2）的典型寄存器到寄存器（Reg-to-Reg）路径，关键时序参数定义如下：

- **建立时间（Setup Time，$t_{su}$ ）** ：时钟有效沿到来 **之前** ，触发器数据输入端必须保持稳定的最小时间。
- **保持时间（Hold Time，$t_h$ ）** ：时钟有效沿到来 **之后** ，触发器数据输入端必须继续保持稳定的最小时间。
- **时钟到输出延迟（Clock-to-Q）** ：时钟沿触发至输出 $Q$ 稳定的最大延迟记为 $t_{pcq}$ ，最早开始变化的最小延迟记为 $t_{ccq}$ 。
- **时钟偏斜（Clock Skew，$t_{skew}$ ）** ：同一时钟沿到达捕获触发器与发射触发器的时间差：

```math
t_{skew} = t_{clk,\text{capture}} - t_{clk,\text{launch}}
```

- **时钟抖动（Clock Jitter，$t_{jitter}$ ）** ：实际时钟周期相对理想周期的随机不确定偏差。

为确保数据被正确采样，路径必须同时满足 **建立时间约束** 和 **保持时间约束** ：

**1. 建立时间约束** （发射沿发出的数据必须在下一个捕获沿减去 $t_{su}$ 前到达并稳定）：

```math
T_{clk} + t_{skew} \ge t_{pcq} + t_{pd,\text{comb}} + t_{su} + t_{jitter}
```

由此确定电路的最小允许时钟周期与 **最高工作频率** $f_{max}$ ：

```math
f_{max} = \frac{1}{T_{clk,\min}} = \frac{1}{t_{pcq} + t_{pd,\text{comb}} + t_{su} + t_{jitter} - t_{skew}}
```

*修复建立时间违例的常用方法* ：降低时钟频率、插入流水线寄存器拆分关键路径组合逻辑、逻辑优化减少门级数、寄存器重定时（Retiming）、换用更快的单元库。

**2. 保持时间约束** （同一时钟沿新发射的数据不能过早到达而覆盖捕获触发器正在采样的旧数据）：

```math
t_{ccq} + t_{cd,\text{comb}} \ge t_h + t_{skew}
```

*关键结论* ：保持时间约束 **与时钟周期 $T_{clk}$ 无关** ，一旦发生保持时间违例无法通过降频修复，必须在最短路径中插入缓冲器（Buffer）增加延迟或减小正时钟偏斜。

#### 亚稳态与跨时钟域（Metastability & CDC）

当异步输入信号在触发器的建立/保持时间窗口内发生跳变时，触发器可能进入介于逻辑`0`和`1`之间的 **亚稳态（Metastability）** ，输出需经历一段随机恢复时间才能收敛至稳定态。系统的抗亚稳态可靠性由 **平均无故障时间（MTBF）** 衡量：

```math
\text{MTBF} = \frac{e^{t_{res} / \tau}}{T_0 \cdot f_{clk} \cdot f_{data}}
```

其中 $t_{res}$ 为留给亚稳态恢复的裕量时间（两级同步器中约为 $T_{clk} - t_{pcq} - t_{su}$ ）， $\tau$ 与 $T_0$ 为与触发器工艺相关的常数， $f_{clk}$ 为目的时钟频率， $f_{data}$ 为异步输入跳变频率。

- **跨时钟域（CDC）常用处理策略** ：
  - 单比特电平或慢变控制信号：采用 **两级（或多级）触发器同步器** 显著增大 $t_{res}$ 、成数量级提升 MTBF。
  - 快时钟域到慢时钟域的单周期脉冲：需先经脉宽展宽或电平翻转（Toggle）同步，或采用 `Req/Ack` 握手协议避免漏采。
  - 多比特数据流：不可直接对普通二进制总线逐位打两拍（因各比特延迟差异会导致采样撕裂），应采用 **格雷码指针的异步FIFO** 或握手使能门控方案。
  - 异步复位信号：工程上推荐采用 **异步复位、同步释放（Async Assert, Sync Deassert）** ，消除复位撤离瞬间违背恢复/移除时间（Recovery / Removal Time）引发的亚稳态。

### 3.4 D触发器（D Flip-Flop）

#### 基本原理

**D触发器** 是边沿触发的1比特存储单元，特性方程为 $Q^{n+1} = D$ 。仅在时钟有效沿（通常为上升沿）采样输入`d`并更新输出`q`，其余时间保持状态不变。按复位方式分为：

- **异步复位** ：复位信号一有效即立即清零，不依赖时钟沿。
- **同步复位** ：仅在时钟有效沿检测到复位有效时才清零。

#### Verilog实现

```verilog
module dff_arst_en (
    input  wire clk,
    input  wire rst_n,
    input  wire en,
    input  wire d,
    output reg  q
);
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            q <= 1'b0;
        end else if (en) begin
            q <= d;
        end
    end
endmodule

module dff_srst (
    input  wire clk,
    input  wire rst_n,
    input  wire d,
    output reg  q
);
    always @(posedge clk) begin
        if (!rst_n) begin
            q <= 1'b0;
        end else begin
            q <= d;
        end
    end
endmodule
```

### 3.5 JK触发器与T触发器（JK & T Flip-Flop）

#### 基本原理

- **JK触发器** ：功能最完备的双输入边沿触发器，特性方程为 $Q^{n+1} = J\overline{Q^n} + \overline{K}Q^n$ 。当`{j, k}`为`2'b00`保持、`2'b01`置0、`2'b10`置1、`2'b11`翻转，消除了SR触发器的不定态。
- **T触发器** ：单输入控制翻转的边沿触发器，特性方程为 $Q^{n+1} = T \oplus Q^n$ 。`t=0`时保持原态，`t=1`时输出翻转；令`t=1`即构成二分频电路，常用于计数器与分频电路设计。

#### Verilog实现

```verilog
module jk_ff (
    input  wire clk,
    input  wire rst_n,
    input  wire j,
    input  wire k,
    output reg  q
);
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            q <= 1'b0;
        end else begin
            case ({j, k})
                2'b00:   q <= q;
                2'b01:   q <= 1'b0;
                2'b10:   q <= 1'b1;
                2'b11:   q <= ~q;
                default: q <= q;
            endcase
        end
    end
endmodule

module t_ff (
    input  wire clk,
    input  wire rst_n,
    input  wire t,
    output reg  q
);
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            q <= 1'b0;
        end else if (t) begin
            q <= ~q;
        end
    end
endmodule
```

### 3.6 寄存器堆（Register File）

#### 基本原理

**寄存器堆** 由多组多位寄存器（每组由多个D触发器并联构成）按地址组织，并配合写译码器与读多路选择器组成。典型结构支持时钟上升沿同步写入、组合逻辑多端口同时读取，是处理器通用寄存器组的核心单元。深度为 $2^{AW}$ 、位宽为 $DW$ 的寄存器堆总存储容量为 $DW \times 2^{AW}$ 比特。

#### Verilog实现

```verilog
module reg_file #(
    parameter DATA_W = 32,
    parameter ADDR_W = 5
) (
    input  wire              clk,
    input  wire              we,
    input  wire [ADDR_W-1:0] waddr,
    input  wire [DATA_W-1:0] wdata,
    input  wire [ADDR_W-1:0] raddr1,
    input  wire [ADDR_W-1:0] raddr2,
    output wire [DATA_W-1:0] rdata1,
    output wire [DATA_W-1:0] rdata2
);
    localparam DEPTH = (1 << ADDR_W);
    reg [DATA_W-1:0] mem [0:DEPTH-1];

    always @(posedge clk) begin
        if (we) begin
            mem[waddr] <= wdata;
        end
    end

    assign rdata1 = mem[raddr1];
    assign rdata2 = mem[raddr2];
endmodule
```

### 3.7 移位寄存器（Shift Register）

#### 基本原理

**移位寄存器** 由多个D触发器首尾级联构成，每个时钟沿将数据向左或向右移动1位。按输入输出方式可分为串入串出（SISO）、串入并出（SIPO）、并入串出（PISO）和并入并出（PIPO）；配合多路选择控制，可实现保持、左移、右移和并行加载四种模式，常用于串并转换、数据延迟打拍，以及附加异或反馈构成的伪随机序列发生器（LFSR）与环形/扭环形计数器。

#### Verilog实现

```verilog
module shift_reg #(
    parameter WIDTH = 8
) (
    input  wire             clk,
    input  wire             rst_n,
    input  wire [1:0]       mode, // 2'b00: 保持, 2'b01: 右移, 2'b10: 左移, 2'b11: 并行加载
    input  wire             sin,
    input  wire [WIDTH-1:0] din,
    output reg  [WIDTH-1:0] q
);
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            q <= {WIDTH{1'b0}};
        end else begin
            case (mode)
                2'b00:   q <= q;
                2'b01:   q <= {sin, q[WIDTH-1:1]};
                2'b10:   q <= {q[WIDTH-2:0], sin};
                2'b11:   q <= din;
                default: q <= q;
            endcase
        end
    end
endmodule
```

### 3.8 同步计数器（Counter）

#### 基本原理

**同步计数器** 在使能有效时，每个时钟上升沿按固定步长递增（或递减）。模 $N$ （进制为 $N$ ）计数器从`0`计至`N-1`后在下一拍回零，并在计满且使能有效时产生进位标志`carry`，其所需最少触发器位数满足：

```math
W \ge \lceil \log_2 N \rceil
```

（注：由 $n$ 级移位寄存器构成的环形计数器有效模数为 $n$ ，而将末级反相反馈至首级的扭环形/Johnson 计数器有效模数为 $2n$ 。）同步计数器广泛用于定时、分频与地址递增。

#### Verilog实现

```verilog
module mod_n_counter #(
    parameter MOD   = 10,
    parameter WIDTH = 4
) (
    input  wire             clk,
    input  wire             rst_n,
    input  wire             en,
    output reg  [WIDTH-1:0] cnt,
    output wire             carry
);
    localparam [WIDTH-1:0] MAX_VAL = MOD - 1;

    assign carry = en && (cnt == MAX_VAL);

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cnt <= {WIDTH{1'b0}};
        end else if (en) begin
            if (cnt == MAX_VAL) begin
                cnt <= {WIDTH{1'b0}};
            end else begin
                cnt <= cnt + {{(WIDTH-1){1'b0}}, 1'b1};
            end
        end
    end
endmodule
```

### 3.9 边沿检测器（Edge Detector）

#### 基本原理

**边沿检测器** 利用1级寄存器将当前时钟域输入信号`sig_in`延迟1拍得到`sig_d`，通过比较当前值与上一拍值即可在跳变当拍产生单周期脉冲：

- 上升沿：`sig_in & ~sig_d`
- 下降沿：`~sig_in & sig_d`
- 双边沿：`sig_in ^ sig_d`

若输入来自异步时钟域，需先经两级同步器同步后再接入边沿检测。

#### Verilog实现

```verilog
module edge_detector (
    input  wire clk,
    input  wire rst_n,
    input  wire sig_in,
    output wire pos_edge,
    output wire neg_edge,
    output wire any_edge
);
    reg sig_d;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            sig_d <= 1'b0;
        end else begin
            sig_d <= sig_in;
        end
    end

    assign pos_edge =  sig_in & ~sig_d;
    assign neg_edge = ~sig_in &  sig_d;
    assign any_edge =  sig_in ^  sig_d;
endmodule
```

### 3.10 两级触发器同步器（2-FF Synchronizer）

#### 基本原理

**两级触发器同步器** 用于降低异步信号跨时钟域（CDC）采样违背建立/保持时间导致的亚稳态风险。通过在目标时钟域串联两级D触发器打拍，为第一级触发器留出完整的1个时钟周期用于亚稳态收敛（使 MTBF 指数级提高），大幅降低亚稳态传播至后续逻辑的概率。仅适用于单比特慢变控制信号或格雷码，不可直接用于多比特普通二进制总线。

#### Verilog实现

```verilog
module sync_2ff #(
    parameter WIDTH = 1
) (
    input  wire             clk,
    input  wire             rst_n,
    input  wire [WIDTH-1:0] din,
    output wire [WIDTH-1:0] dout
);
    reg [WIDTH-1:0] sync_stage1;
    reg [WIDTH-1:0] sync_stage2;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            sync_stage1 <= {WIDTH{1'b0}};
            sync_stage2 <= {WIDTH{1'b0}};
        end else begin
            sync_stage1 <= din;
            sync_stage2 <= sync_stage1;
        end
    end

    assign dout = sync_stage2;
endmodule
```

### 3.11 有限状态机（FSM）

#### 基本原理

**有限状态机** 由现态寄存器、次态组合逻辑和输出逻辑三部分组成。按输出依赖关系分为：

- **Moore型** ：输出仅与当前状态有关，即 $\mathbf{Y} = F(\mathbf{Q}^n)$ 。
- **Mealy型** ：输出与当前状态及当前输入共同有关，即 $\mathbf{Y} = F(\mathbf{X}, \mathbf{Q}^n)$ 。

工程中常采用 **三段式** 写法：第一段时序逻辑更新现态，第二段组合逻辑译码次态，第三段按次态寄存输出以消除组合输出毛刺（相比二段式的组合输出更利于时序收敛）。下面以支持重叠检测的`1011`序列检测器（Moore型）为例。

#### Verilog实现

```verilog
module seq_detect_1011 (
    input  wire clk,
    input  wire rst_n,
    input  wire din,
    output reg  detected
);
    localparam [2:0] S0 = 3'd0, // 初始态
                     S1 = 3'd1, // 已匹配 1
                     S2 = 3'd2, // 已匹配 10
                     S3 = 3'd3, // 已匹配 101
                     S4 = 3'd4; // 已匹配 1011

    reg [2:0] state;
    reg [2:0] next_state;

    // 第一段：时序逻辑更新现态
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            state <= S0;
        end else begin
            state <= next_state;
        end
    end

    // 第二段：组合逻辑计算次态
    always @(*) begin
        case (state)
            S0:      next_state = din ? S1 : S0;
            S1:      next_state = din ? S1 : S2;
            S2:      next_state = din ? S3 : S0;
            S3:      next_state = din ? S4 : S2;
            S4:      next_state = din ? S1 : S2;
            default: next_state = S0;
        endcase
    end

    // 第三段：寄存输出，避免毛刺
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            detected <= 1'b0;
        end else begin
            detected <= (next_state == S4);
        end
    end
endmodule
```

### 3.12 时钟分频器（Clock Divider）

#### 基本原理

**时钟分频器** 用于将输入时钟按整数分频系数 $N$ 降频输出（ $f_{out} = f_{in} / N$ ）：

- **偶数分频** （ $N$ 为偶数，50%占空比）：计数器每计满 $N/2$ 个周期翻转一次输出时钟。
- **奇数分频** （ $N \ge 3$ 为奇数，50%占空比）：在时钟上升沿生成高电平持续 $(N-1)/2$ 个周期的脉冲`clk_p`，再利用时钟下降沿将`clk_p`延迟半个周期得到`clk_n`，二者相或`clk_p | clk_n`即得到高电平与低电平均为 $N/2$ 周期的50%占空比分频时钟。

（注：在 FPGA/ASIC 工程中，低频使能通常优先采用同步时钟使能脉冲而非直接将逻辑生成的分频信号作为时钟树驱动触发器，以避免额外时钟偏斜。）

#### Verilog实现

```verilog
module clk_div_even #(
    parameter DIV   = 4, // 必须为大于等于2的偶数
    parameter WIDTH = 2
) (
    input  wire clk,
    input  wire rst_n,
    output reg  clk_out
);
    localparam integer HALF_MAX = (DIV / 2) - 1;
    reg [WIDTH-1:0] cnt;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cnt     <= {WIDTH{1'b0}};
            clk_out <= 1'b0;
        end else if (cnt == HALF_MAX[WIDTH-1:0]) begin
            cnt     <= {WIDTH{1'b0}};
            clk_out <= ~clk_out;
        end else begin
            cnt <= cnt + {{(WIDTH-1){1'b0}}, 1'b1};
        end
    end
endmodule

module clk_div_odd #(
    parameter DIV   = 5, // 必须为大于等于3的奇数
    parameter WIDTH = 3
) (
    input  wire clk,
    input  wire rst_n,
    output wire clk_out
);
    localparam [WIDTH-1:0] MAX_VAL = DIV - 1;
    localparam [WIDTH-1:0] HALF    = (DIV - 1) / 2;

    reg [WIDTH-1:0] cnt;
    reg             clk_p;
    reg             clk_n;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cnt   <= {WIDTH{1'b0}};
            clk_p <= 1'b0;
        end else begin
            cnt   <= (cnt == MAX_VAL) ? {WIDTH{1'b0}} : (cnt + {{(WIDTH-1){1'b0}}, 1'b1});
            clk_p <= (cnt < HALF);
        end
    end

    always @(negedge clk or negedge rst_n) begin
        if (!rst_n) begin
            clk_n <= 1'b0;
        end else begin
            clk_n <= clk_p;
        end
    end

    assign clk_out = clk_p | clk_n;
endmodule
```

### 3.13 轮询仲裁器（Round-Robin Arbiter）

#### 基本原理

**轮询仲裁器** 为防止固定优先级导致的低优先级饥饿，每次授权后动态旋转优先级。采用掩码法实现：维护寄存器`mask`屏蔽上次胜出者及其更低位；本周期先对`req & mask`做最低位固定优先级仲裁，若掩码后无有效请求则回卷至原始`req`做固定优先级仲裁；发生授权后将`mask`更新为`~((grant - 1) | grant)`，使下一次从上次胜出者的更高一位开始轮询。

#### Verilog实现

```verilog
module rr_arbiter #(
    parameter WIDTH = 4
) (
    input  wire             clk,
    input  wire             rst_n,
    input  wire [WIDTH-1:0] req,
    output wire [WIDTH-1:0] grant
);
    localparam [WIDTH-1:0] ONE = {{(WIDTH-1){1'b0}}, 1'b1};

    reg  [WIDTH-1:0] mask;
    wire [WIDTH-1:0] masked_req;
    wire [WIDTH-1:0] masked_grant;
    wire [WIDTH-1:0] raw_grant;

    assign masked_req   = req & mask;
    assign masked_grant = masked_req & (~masked_req + ONE);
    assign raw_grant    = req & (~req + ONE);
    assign grant        = (|masked_req) ? masked_grant : raw_grant;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            mask <= {WIDTH{1'b1}};
        end else if (|grant) begin
            mask <= ~((grant - ONE) | grant);
        end
    end
endmodule
```

### 3.14 同步FIFO（Synchronous FIFO）

#### 基本原理

**同步FIFO** 在单一时钟域内实现先入先出数据缓冲，由双口存储阵列和读写指针构成。当深度为 $2^{AW}$ 时，将读写指针扩展1位至 $AW+1$ 位，最高位作为折返圈数标志：

- **判空** ：`w_ptr == r_ptr`（折返位与地址位全相等）。
- **判满** ：`w_ptr[AW] != r_ptr[AW]`且`w_ptr[AW-1:0] == r_ptr[AW-1:0]`（写指针领先读指针整一圈）。

#### Verilog实现

```verilog
module sync_fifo #(
    parameter DATA_W = 8,
    parameter ADDR_W = 4
) (
    input  wire              clk,
    input  wire              rst_n,
    input  wire              wr_en,
    input  wire [DATA_W-1:0] din,
    input  wire              rd_en,
    output reg  [DATA_W-1:0] dout,
    output wire              full,
    output wire              empty
);
    localparam DEPTH = (1 << ADDR_W);
    localparam [ADDR_W:0] ONE = {{ADDR_W{1'b0}}, 1'b1};

    reg [DATA_W-1:0] mem [0:DEPTH-1];
    reg [ADDR_W:0]   w_ptr;
    reg [ADDR_W:0]   r_ptr;

    wire w_fire = wr_en && !full;
    wire r_fire = rd_en && !empty;

    assign empty = (w_ptr == r_ptr);
    assign full  = (w_ptr[ADDR_W] != r_ptr[ADDR_W]) &&
                   (w_ptr[ADDR_W-1:0] == r_ptr[ADDR_W-1:0]);

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            w_ptr <= {(ADDR_W+1){1'b0}};
        end else if (w_fire) begin
            mem[w_ptr[ADDR_W-1:0]] <= din;
            w_ptr                  <= w_ptr + ONE;
        end
    end

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            r_ptr <= {(ADDR_W+1){1'b0}};
            dout  <= {DATA_W{1'b0}};
        end else if (r_fire) begin
            dout  <= mem[r_ptr[ADDR_W-1:0]];
            r_ptr <= r_ptr + ONE;
        end
    end
endmodule
```

### 3.15 异步FIFO（Asynchronous FIFO）

#### 基本原理

**异步FIFO** 用于读写处于不同时钟域的多比特数据流缓冲，深度需为2的幂次（且`ADDR_W >= 2`）。核心机制如下：

1. 读写指针各自扩展1位，先转为格雷码再经两级触发器同步到对方时钟域，保证每次指针递增仅翻转1比特，避免多比特CDC采错。
2. **读域判空** ：读指针次态格雷码与同步后的写指针格雷码完全相等（`rgray_next == wgray_sync2`）。
3. **写域判满** ：由于格雷码镜像对称特性，写指针领先读指针一圈时对应格雷码的最高两位均取反、其余低位相等（`wgray_next == {~rgray_sync2[AW:AW-1], rgray_sync2[AW-2:0]}`）。
4. 跨时钟域同步延迟会使空满标志趋于保守（“假满”或“假空”），但不会导致上溢或下溢。
5. **最小深度估算** ：在写时钟 $f_w$ 、读时钟 $f_r$ （背靠背最坏突发写入 $B$ 个数据时，写时间 $T_w = B / f_w$ ，期间最多读出 $\lfloor T_w \cdot f_r \rfloor$ 个数据）下，所需最小 FIFO 深度近似满足（工程中再向上取最近的 $2^{AW}$ ）：

```math
D_{\min} \ge B - \left\lfloor \frac{B \cdot f_r}{f_w} \right\rfloor
```

#### Verilog实现

```verilog
module async_fifo #(
    parameter DATA_W = 8,
    parameter ADDR_W = 4 // 要求 ADDR_W >= 2
) (
    input  wire              wclk,
    input  wire              wrst_n,
    input  wire              wr_en,
    input  wire [DATA_W-1:0] din,
    output reg               wfull,

    input  wire              rclk,
    input  wire              rrst_n,
    input  wire              rd_en,
    output reg  [DATA_W-1:0] dout,
    output reg               rempty
);
    localparam DEPTH = (1 << ADDR_W);
    localparam [ADDR_W:0] ONE = {{ADDR_W{1'b0}}, 1'b1};

    reg [DATA_W-1:0] mem [0:DEPTH-1];

    // 写时钟域指针与同步寄存器
    reg  [ADDR_W:0] wbin;
    reg  [ADDR_W:0] wgray;
    reg  [ADDR_W:0] rgray_sync1;
    reg  [ADDR_W:0] rgray_sync2;

    wire [ADDR_W:0] wbin_next;
    wire [ADDR_W:0] wgray_next;
    wire            wfull_next;

    // 读时钟域指针与同步寄存器
    reg  [ADDR_W:0] rbin;
    reg  [ADDR_W:0] rgray;
    reg  [ADDR_W:0] wgray_sync1;
    reg  [ADDR_W:0] wgray_sync2;

    wire [ADDR_W:0] rbin_next;
    wire [ADDR_W:0] rgray_next;
    wire            rempty_next;

    // ---------------- 写时钟域 ----------------
    assign wbin_next  = wbin + ((wr_en && !wfull) ? ONE : {(ADDR_W+1){1'b0}});
    assign wgray_next = wbin_next ^ (wbin_next >> 1);
    assign wfull_next = (wgray_next == {~rgray_sync2[ADDR_W:ADDR_W-1], rgray_sync2[ADDR_W-2:0]});

    always @(posedge wclk) begin
        if (wr_en && !wfull) begin
            mem[wbin[ADDR_W-1:0]] <= din;
        end
    end

    always @(posedge wclk or negedge wrst_n) begin
        if (!wrst_n) begin
            wbin        <= {(ADDR_W+1){1'b0}};
            wgray       <= {(ADDR_W+1){1'b0}};
            wfull       <= 1'b0;
            rgray_sync1 <= {(ADDR_W+1){1'b0}};
            rgray_sync2 <= {(ADDR_W+1){1'b0}};
        end else begin
            wbin        <= wbin_next;
            wgray       <= wgray_next;
            wfull       <= wfull_next;
            rgray_sync1 <= rgray;
            rgray_sync2 <= rgray_sync1;
        end
    end

    // ---------------- 读时钟域 ----------------
    assign rbin_next   = rbin + ((rd_en && !rempty) ? ONE : {(ADDR_W+1){1'b0}});
    assign rgray_next  = rbin_next ^ (rbin_next >> 1);
    assign rempty_next = (rgray_next == wgray_sync2);

    always @(posedge rclk or negedge rrst_n) begin
        if (!rrst_n) begin
            rbin        <= {(ADDR_W+1){1'b0}};
            rgray       <= {(ADDR_W+1){1'b0}};
            rempty      <= 1'b1;
            dout        <= {DATA_W{1'b0}};
            wgray_sync1 <= {(ADDR_W+1){1'b0}};
            wgray_sync2 <= {(ADDR_W+1){1'b0}};
        end else begin
            if (rd_en && !rempty) begin
                dout <= mem[rbin[ADDR_W-1:0]];
            end
            rbin        <= rbin_next;
            rgray       <= rgray_next;
            rempty      <= rempty_next;
            wgray_sync1 <= wgray;
            wgray_sync2 <= wgray_sync1;
        end
    end
endmodule
```
