# CPU设计与微架构理论笔记

> 本目录沉淀处理器微架构与CPU设计的通用理论知识，聚焦“指令集（ISA）之下、RTL门级实现之上”的核心机制、硬件数据结构、状态转换与PPA（性能/功耗/面积）权衡。语法细节与通用Verilog模块代码不在此重复收录。

## 定位与当前主线

本专题采用 **规划先行、按需创建** 的分卷方式维护：先在总纲明确完整知识版图，具体分卷文档随学习进度按需新建，避免大量空壳文件。

当前阶段优先聚焦 **处理器前端** 、 **Cache与存储层次** 以及 **缓存一致性与TileLink协议** 三条主线，它们在现代处理器中的拓扑位置如下：

```text
+--------------------------------------------------------------------------+
|                                 Frontend                                 |
|     BPU (uBTB / BTB / TAGE / RAS) ---> FTQ ---> IFU ---> IBuffer         |
+--------------------------------------------------|----------+------------+
                                       Fetch Req   |          | Inst Stream
                                                   v          v
                              +----------------------+  +-------------------+
                              |   L1 ICache / ITLB   |  | OoO Backend / LSU |
                              +----------------------+  +-------------------+
                                         |                        |
                              TL-UL / UH |             Load/Store |
                                         |                        v
                                         |              +-------------------+
                                         |              | L1 DCache / DTLB  |
                                         |              +-------------------+
                                         |                        |
                                         |             TL-C (A~E) |
                                         +------------+-----------+
                                                      v
                                       +-----------------------------+
                                       |  L2 / LLC & TileLink / NoC  |
                                       +-----------------------------+
```

## 分卷规划（按需创建）

> 说明：状态为`待创建`的卷仅列出规划文件名，暂不建立链接；对应文件创建后更新为可点击的仓内相对路径链接。


| 序号 | 规划文件                                         |  状态  |  阶段优先级  | 核心主题                                                                                                                                                                       |
| :----: | :------------------------------------------------- | :------: | :------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  01  | `01_digital_timing_basics.md`                    | 待创建 |   按需补充   | 数字逻辑、算术电路代价直觉（加法器树/乘法器/SRAM/CAM）、建立保持时间、时钟偏斜、亚稳态与CDC理论                                                                                |
|  02  | `02_isa_and_pipeline.md`                         | 待创建 |   按需补充   | 性能量化（CPU时间/IPC/Amdahl/Roofline）、ISA与微架构边界、经典五级流水线、冒险与精确异常                                                                                       |
|  03  | `03_frontend_and_bpu.md`                         | 待创建 | **当前优先** | 解耦前端（FTQ/Fetch Buffer）、跨Cache Line与RVC取指对齐、预译码、分支预测（BHT/Gshare/TAGE、BTB/uBTB、RAS、ITTAGE）与误预测恢复                                                |
|  04  | `04_ooo_backend.md`                              | 待创建 |   按需补充   | 数据相关、Tomasulo演进、寄存器重命名（RAT/Free List/PRF）、发射队列与Wakeup-Select、Bypass网络、ROB顺序提交与恢复                                                              |
|  05  | [05_cache_vm_and_lsu.md](05_cache_vm_and_lsu.md) | 已创建 | **当前优先** | Cache组织与相联度、替换策略（LRU/PLRU/SRRIP）、写策略与Write Buffer、VIPT别名、非阻塞Cache与MSHR、硬件预取；TLB/PTW/ASID；LSU访存队列与转发消歧                                |
|  06  | `06_coherence_and_memory_model.md`               | 待创建 | **当前优先** | 多核Cache一致性（监听MSI/MESI/MOESI vs 目录Directory、Inclusive/Exclusive层次、伪共享）；内存一致性模型（SC/TSO/RVWMO、Store Buffer重排、Fence与原子操作）                     |
|  07  | [07_tilelink_and_noc.md](07_tilelink_and_noc.md) | 已创建 | **当前优先** | TileLink协议体系（TL-UL/TL-UH/TL-C）、A/B/C/D/E五通道语义与优先级、权限状态机（None/Branch/Trunk/Tip）与事务流程（Acquire/Grant/Probe/Release）、无死锁与流控；片上互连NoC基础 |
|  08  | `08_ppa_perf_and_verif.md`                       | 待创建 |   按需补充   | PPA权衡与微架构低功耗（Clock Gating/DVFS）、FO4逻辑深度与切拍估算、Top-Down微架构性能分析、DiffTest与形式化等价验证（SEC）思想                                                 |

## 写作与绘图约定

1. **图以纯文本为主** ：结构框图、通路拓扑、状态转换与时序流优先使用ASCII文本图（必要时辅以简洁Mermaid），保持纯文本可检索、易做Git Diff，不生成大量图片文件。
2. **单节写作范式** ：各核心专题尽量按“ **核心问题（瓶颈） → 关键结构与工作机制（表项/状态/流程） → 设计权衡与边界坑点** ”展开，避免堆砌长段RTL代码。
3. **公式兼容规范** ：行内公式统一使用 `$...$` （内部紧贴内容、外侧与相邻字符留空格），复杂多下标或对齐公式使用顶格 `$$` 块，避免在公式中使用容易被Markdown剥离反斜杠的转义符号，确保VS Code与GitHub均可正常渲染。
4. **本地参考资料** ：大型教材PDF统一存放在本目录 `pdf/` 下（如《计算机体系结构：量化研究方法（第6版）》），仓库 `.gitignore` 已忽略 `*.pdf` ，不纳入Git版本跟踪。

## 常用术语缩写速查


| 缩写                | 全称                                                                 | 简释                                                              |
| :-------------------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------ |
| **BPU / BTB / RAS** | Branch Prediction Unit / Branch Target Buffer / Return Address Stack | 分支预测单元 / 分支目标缓冲 / 返回地址栈                          |
| **FTQ**             | Fetch Target Queue                                                   | 解耦前端中连接分支预测与取指单元的预测块队列                      |
| **TAGE**            | TAgged GEometric history length predictor                            | 基于几何增长历史长度与标签匹配的主流条件分支预测器                |
| **VIPT**            | Virtually Indexed, Physically Tagged                                 | 虚索引实标签Cache，用于并行访问Cache与TLB                         |
| **MSHR**            | Miss Status Holding Register                                         | 缺失状态保持寄存器，实现非阻塞Cache并发处理多个Miss               |
| **TLB / PTW**       | Translation Lookaside Buffer / Page Table Walker                     | 地址转换后备缓冲 / 硬件页表遍历器                                 |
| **TL-UL / UH / C**  | TileLink Uncached Lightweight / Uncached Heavyweight / Cached        | TileLink协议的三个符合性层级（无缓存轻/重型与支持一致性的缓存型） |
| **MESI / MOESI**    | Modified / Owned / Exclusive / Shared / Invalid                      | 经典缓存一致性状态机                                              |
| **PPA**             | Power, Performance, Area                                             | 芯片设计核心三要素：功耗、性能与面积                              |
