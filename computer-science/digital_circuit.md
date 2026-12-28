# 常用组合逻辑与时序逻辑模块

## 一、组合逻辑模块

### 1.1 多路选择器（MUX）

#### 基本原理

**多路选择器** 根据 $n$ 位选择信号`sel`，从 $2^n$ 路输入数据中选通唯一一路送至输出端，其逻辑函数为：

$$
Y = \sum_{i=0}^{2^n-1} m_i \cdot D_i
$$

其中 $m_i$ 为选择信号`sel`对应的最小项。设计中需覆盖`sel`的全部取值（含`default`分支），以避免组合逻辑中综合出不必要的锁存器。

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

### 1.2 译码器（Decoder）

#### 基本原理

**译码器** 将 $n$ 位二进制编码映射为 $2^n$ 位独热码（one-hot）输出。当使能端`en`有效时，仅有与输入二进制值对应的那一位输出为`1`，其余位为`0`；使能无效时全部输出`0`。常用于地址译码与片选控制。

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

### 1.3 优先编码器（Priority Encoder）

#### 基本原理

**优先编码器** 将 $2^n$ 路输入请求压缩为 $n$ 位二进制编号。当多个输入同时为`1`时，仅响应优先级最高的一位（下面以高位优先为例）。由于输入全`0`与第0位有效对应的编码均为`0`，需额外输出有效标志`valid`加以区分。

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

### 1.4 半加器与全加器（Half Adder & Full Adder）

#### 基本原理

- **半加器** ：实现2个1比特二进制数相加，不考虑低位进位，逻辑关系为：

  $$
  S = A \oplus B, \quad C_{out} = A \cdot B
  $$

- **全加器** ：在半加器基础上加入低位进位 $C_{in}$ ，逻辑关系为：

  $$
  S = A \oplus B \oplus C_{in}, \quad C_{out} = (A \cdot B) + C_{in} \cdot (A \oplus B)
  $$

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

### 1.5 行波进位加法器（RCA）与超前进位加法器（CLA）

#### 基本原理

- **行波进位加法器（RCA）** ：将 $N$ 个全加器串行级联，低位进位逐级传向高位。结构简单、面积小，但进位关键路径延迟随位宽呈 $O(N)$ 线性增长。
- **超前进位加法器（CLA）** ：为每一位定义进位生成信号 $G_i = A_i \cdot B_i$ 与进位传播信号 $P_i = A_i \oplus B_i$ ，则进位递推式 $C_{i+1} = G_i + P_i C_i$ 可并行展开为仅依赖 $G$ 、 $P$ 和 $C_0$ 的组合表达式，最终各位和为 $S_i = P_i \oplus C_i$ ，从而大幅压缩进位传播延迟。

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

### 1.6 数值比较器（Comparator）

#### 基本原理

**数值比较器** 比较两个 $N$ 位二进制数 $A$ 、 $B$ 的大小，输出大于（`gt`）、等于（`eq`）和小于（`lt`）三个互斥标志。硬件上从最高位向最低位逐位判别：高位不同即决定大小，高位相等则继续比较次高位；全部位均相等时`eq`有效。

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

### 1.7 桶形移位器（Barrel Shifter）

#### 基本原理

**桶形移位器** 由 $\log_2 N$ 级2选1多路选择器阵列级联而成，第 $k$ 级根据移位量`shamt[k]`决定是否执行 $2^k$ 位移动。通过二进制权重组合，可在单周期组合逻辑内完成任意位移量的逻辑左移（SLL）、逻辑右移（SRL）或算术右移（SRA，右移高位补符号位）。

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

### 1.8 奇偶校验器（Parity Generator / Checker）

#### 基本原理

**奇偶校验器** 利用按位异或统计数据中`1`的个数奇偶性，用于检测单比特传输或存储错误：

- **偶校验位** ：`even_parity = ^data`，附带校验位后总`1`数为偶数。
- **奇校验位** ：`odd_parity = ~(^data)`，附带校验位后总`1`数为奇数。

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

### 1.9 二进制码与格雷码转换器（Binary-Gray Converter）

#### 基本原理

**二进制码与格雷码转换器** 用于在二进制码与格雷码之间互转。格雷码的特点是任意相邻数值之间仅翻转1比特，常用于跨时钟域传输指针以消除多比特同时翻转导致的采错风险：

- **二进制转格雷码** ：最高位保持不变，其余各位与更高一位异或，即 $G = B \oplus (B \gg 1)$ 。
- **格雷码转二进制** ：最高位保持不变，其余各位满足 $B_i = B_{i+1} \oplus G_i$ ，展开后等价于高位前缀异或 $B_i = \bigoplus_{k=i}^{W-1} G_k$ 。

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

### 1.10 算术逻辑单元（ALU）

#### 基本原理

**算术逻辑单元（ALU）** 根据操作码`op`对两路操作数执行算术运算（加、减、有符号比较）及按位逻辑/移位运算，并生成零标志`zero`、进位`cout`及有符号溢出标志`overflow`：

- 加法溢出：两操作数同号而结果异号。
- 减法溢出：两操作数异号且结果与被减数异号。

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

### 1.11 固定优先级仲裁器（Fixed-Priority Arbiter）

#### 基本原理

**固定优先级仲裁器** 从多路并发请求`req`中按预设优先序选出唯一一路生成独热授权信号`grant`。若设定最低位`req[0]`优先级最高，利用补码性质：

$$
\text{grant} = \text{req} \ \& \ (\sim\text{req} + 1)
$$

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

## 二、时序逻辑模块

### 2.1 D触发器（D Flip-Flop）

#### 基本原理

**D触发器** 是边沿触发的1比特存储单元，仅在时钟有效沿（通常为上升沿）采样输入`d`并更新输出`q`，其余时间保持状态不变。按复位方式分为：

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

### 2.2 寄存器堆（Register File）

#### 基本原理

**寄存器堆** 由多组多位寄存器（每组由多个D触发器并联构成）按地址组织，并配合写译码器与读多路选择器组成。典型结构支持时钟上升沿同步写入、组合逻辑多端口同时读取，是处理器通用寄存器组的核心单元。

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

### 2.3 移位寄存器（Shift Register）

#### 基本原理

**移位寄存器** 由多个D触发器首尾级联构成，每个时钟沿将数据向左或向右移动1位。配合多路选择控制，可实现保持、左移、右移和并行加载四种模式，常用于串并转换与数据延迟打拍。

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

### 2.4 同步计数器（Counter）

#### 基本原理

**同步计数器** 在使能有效时，每个时钟上升沿按固定步长递增（或递减）。模 $N$ 计数器从`0`计至`N-1`后在下一拍回零，并在计满且使能有效时产生进位标志`carry`，可用于定时、分频与地址递增。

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

### 2.5 边沿检测器（Edge Detector）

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

### 2.6 两级触发器同步器（2-FF Synchronizer）

#### 基本原理

**两级触发器同步器** 用于降低异步信号跨时钟域（CDC）采样违背建立/保持时间导致的亚稳态风险。通过在目标时钟域串联两级D触发器打拍，为第一级触发器留出完整的1个时钟周期用于亚稳态收敛，大幅降低亚稳态传播至后续逻辑的概率（提高MTBF）。仅适用于单比特慢变控制信号或格雷码，不可直接用于多比特普通二进制总线。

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

### 2.7 有限状态机（FSM）

#### 基本原理

**有限状态机** 由现态寄存器、次态组合逻辑和输出逻辑三部分组成。按输出依赖关系分为：

- **Moore型** ：输出仅与当前状态有关。
- **Mealy型** ：输出与当前状态及当前输入共同有关。

工程中常采用三段式写法：第一段时序逻辑更新现态，第二段组合逻辑译码次态，第三段按次态寄存输出以消除组合输出毛刺。下面以支持重叠检测的`1011`序列检测器（Moore型）为例。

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

### 2.8 时钟分频器（Clock Divider）

#### 基本原理

**时钟分频器** 用于将输入时钟按整数分频系数 $N$ 降频输出：

- **偶数分频** （ $N$ 为偶数，50%占空比）：计数器每计满 $N/2$ 个周期翻转一次输出时钟。
- **奇数分频** （ $N \ge 3$ 为奇数，50%占空比）：在时钟上升沿生成高电平持续 $(N-1)/2$ 个周期的脉冲`clk_p`，再利用时钟下降沿将`clk_p`延迟半个周期得到`clk_n`，二者相或`clk_p | clk_n`即得到高电平与低电平均为 $N/2$ 周期的50%占空比分频时钟。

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

### 2.9 轮询仲裁器（Round-Robin Arbiter）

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

### 2.10 同步FIFO（Synchronous FIFO）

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

### 2.11 异步FIFO（Asynchronous FIFO）

#### 基本原理

**异步FIFO** 用于读写处于不同时钟域的多比特数据流缓冲，深度需为2的幂次（且`ADDR_W >= 2`）。核心机制如下：

1. 读写指针各自扩展1位，先转为格雷码再经两级触发器同步到对方时钟域，保证每次指针递增仅翻转1比特，避免多比特CDC采错。
2. **读域判空** ：读指针次态格雷码与同步后的写指针格雷码完全相等（`rgray_next == wgray_sync2`）。
3. **写域判满** ：由于格雷码镜像对称特性，写指针领先读指针一圈时对应格雷码的最高两位均取反、其余低位相等（`wgray_next == {~rgray_sync2[AW:AW-1], rgray_sync2[AW-2:0]}`）。
4. 跨时钟域同步延迟会使空满标志趋于保守（“假满”或“假空”），但不会导致上溢或下溢。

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
