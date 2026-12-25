# PTO ISA 教材

## 从第一个 Tile kernel 到虚拟 ISA、后端与性能工程

本教材面向第一次接触 PTO 的读者。学习目标不是记住全部指令名称，而是建立一套可以解释代码、查证语义、定位限制、验证结果和继续深入的完整方法。

教材依据本仓库 `main` 分支中的中文文档、指令参考、公共头文件、教程、测试和示例编写。逐条指令的精确语义仍以 `docs/zh/isa/*.md` 为准，公共 API 形态以 `include/pto/common/pto_instr.hpp` 为准。教材中的概念解释服务于学习，不能替代指令页面中的约束表。

## 学完之后你应当能够做什么

完成主线学习后，读者应当能够：

- 解释 PTO 为什么以 Tile 为核心，而不是把每条操作写成标量循环。
- 读懂 `GlobalTensor`、`Tile`、元素类型、容量形状、有效区域和布局之间的关系。
- 从 `TLOAD → 计算 → TSTORE` 读懂一个最小 kernel，并说明它在 GM、片上 Tile 存储和执行单元之间做了什么。
- 区分 Auto 和 Manual 的职责边界，知道何时需要 `TASSIGN`、Event 或低层 flag。
- 按“语法、操作数、语义、约束、诊断、实现定义行为、兼容性”阅读任意指令页面。
- 分析边界 Tile、有效区域、布局变换、矩阵乘累加和事件依赖中的正确性风险。
- 区分架构定义、实现定义、未指定和非法行为，避免把某一后端的经验误当成 PTO ISA 契约。
- 理解 C++ intrinsic、PTO IR、AS、字节码和后端之间的转换边界。
- 用 CPU Simulator 做功能验证，用目标后端和性能工具做最终验证。
- 面向一个新指令或新后端，写出可执行的来源追踪、约束检查和回归测试计划。

## 阅读前准备

你需要具备以下基础：

- C++ 模板、指针、数组和基本函数调用知识。
- 矩阵乘、归约、广播和数据布局的基本概念。
- 对全局内存、片上存储、流水线和同步有初步认识。

不要求预先了解 Ascend 微架构、编译器后端或 PTO AS。遇到这些概念时，先按本文主线学习，再回到对应原文。

## 一、先建立材料地图

PTO 文档包含多个层次。初学者最容易犯的错误是把示例代码、公共头文件、指令页面和架构契约当成同一种材料。

| 材料 | 主要回答的问题 | 入口 |
|---|---|---|
| 教程 | 如何写出第一个 kernel，代码如何组织 | `docs/zh/coding/tutorial.md` |
| 编程模型 | Tile、GlobalTensor、事件和性能模型是什么 | `docs/zh/coding/Tile.md`、`GlobalTensor.md`、`Event.md`、`opt.md` |
| 指令参考 | 一条指令的操作数、语义和约束是什么 | `docs/zh/isa/README.md`、`docs/zh/isa/<指令>.md` |
| 公共 API | C++ intrinsic 的真实签名和重载是什么 | `include/pto/common/pto_instr.hpp` |
| 虚拟 ISA 手册 | 系统级顺序、IR、字节码和后端一致性契约是什么 | `docs/zh/manual/` |
| 示例与测试 | 代码如何被编译、运行和验证 | `demos/`、`kernels/`、`tests/` |

推荐的权威顺序如下：

1. 用教程建立整体图景。
2. 用编程模型理解对象和数据流。
3. 用指令页面确认单条指令的真实语义。
4. 用公共头文件确认接口签名。
5. 用测试和示例确认实际使用方式。
6. 用虚拟 ISA 手册理解跨层契约和后端边界。

如果这些材料出现差异，不能用“通常如此”掩盖差异。应记录差异发生在哪一层，并以逐条指令语义和公共 API 的实际定义继续核对。

## 二、运行示例：向量加法

贯穿教材的第一个例子是逐 Tile 向量加法：

```text
A[rows, cols] + B[rows, cols] -> C[rows, cols]
```

它包含 PTO 中最重要的四步：

```text
GlobalTensor A/B -> TLOAD -> Tile 运算 TADD -> TSTORE -> GlobalTensor C
```

完整示例见 `docs/zh/coding/tutorial.md` 和 `docs/zh/coding/tutorials/vec-add.md`。阅读时先不要纠结模板参数，先回答四个问题：

1. 哪些对象位于 GM，哪些对象代表片上 Tile？
2. `TLOAD` 之后，数据的形状和有效区域是什么？
3. `TADD` 的输出 Tile 由哪个对象提供存储和类型信息？
4. `TSTORE` 写回的是整个容量形状，还是指令定义的有效区域？

第四个问题不能凭直觉回答。要回到 `TSTORE.md` 和 `conventions.md`，确认该指令的有效域与域外行为。

## 三、Tile 心智模型

### 3.1 Tile 不是普通二维数组

PTO Tile 同时携带五类信息：

- **位置**，例如 `Vec`、`Mat`、`Left`、`Right`、`Acc`。
- **元素类型**，例如 `half`、`float`、整数类型或其他后端支持类型。
- **容量形状**，由 `Rows × Cols` 描述物理存储容量。
- **布局**，包括基础布局以及某些矩阵或分形布局。
- **有效区域**，由运行时有效行列描述实际参与指令语义的域。

这五类信息共同决定一条指令是否可用。只看元素类型或只看二维尺寸是不够的。

### 3.2 容量形状与有效区域

边界 Tile 是理解 PTO 的关键。假设物理容量是 `16 × 64`，但输入矩阵在边界处只剩 `10 × 37`，可以把它理解为：

```text
物理容量       16 × 64
有效区域       10 × 37
有效区域外     由具体指令定义，不能默认清零或保持不变
```

`docs/zh/isa/conventions.md` 明确区分物理形状和有效形状。有效区域变化不会自动改变物理步长，也不会自动缩小底层分配。由此得到三条规则：

1. 分配空间时按物理容量计算。
2. 计算语义按指令定义的有效域解释。
3. 对有效域外数据的任何假设都必须有指令页面依据。

### 3.3 GlobalTensor 是内存视图

`GlobalTensor` 不是把整块 GM 复制到 Tile。它是带有 shape、stride、元素类型和布局解释的内存视图。`TLOAD` 使用这个视图把指定区域搬入 Tile，`TSTORE` 则把 Tile 的定义域写回视图对应的地址范围。

因此排查搬运问题时，应依次检查：

- 起始地址是否对应预期 tile。
- shape 是否描述了正确的逻辑区域。
- stride 是否匹配真实内存布局。
- Tile 的容量和有效区域是否兼容。
- 指令页面是否要求特定布局、对齐或填充模式。

## 四、第一个 kernel 的逐行阅读法

对 `VecAddAutoOneTile` 这类代码，建议按以下顺序阅读：

### 第一步，识别类型

先找 `GlobalTensor` 和 `Tile` 的类型别名。记录元素类型、Tile 位置、容量形状、布局和是否使用动态有效区域。

### 第二步，识别数据来源

检查 `GlobalTensor` 是否从 `__gm__` 指针构造，确认三个视图的起始地址是否正确。

### 第三步，画出数据流

```text
A 的 GlobalTensor ──TLOAD──> aTile ──┐
                                      ├──TADD──> cTile ──TSTORE──> C 的 GlobalTensor
B 的 GlobalTensor ──TLOAD──> bTile ──┘
```

### 第四步，查每条指令

对 `TLOAD`、`TADD`、`TSTORE` 分别打开指令页面，填写下表：

| 项目 | 需要确认的内容 |
|---|---|
| 操作数 | 输入、输出和参数的类型与位置 |
| 语义 | 有效域内每个元素做什么 |
| 约束 | dtype、shape、layout、location、对齐和目标支持 |
| 同步 | 是否有事件参数，前后需要什么顺序 |
| 域外行为 | 是否定义填充、保持、清零或未指定 |
| 后端差异 | A2/A3/A5/CPU 是否有不同实现检查 |

### 第五步，查测试

用 `tests/cpu/st/testcase/tadd/` 中的测试确认输入、输出和边界用例。测试是实现证据，不能替代指令语义，但可以帮助发现示例与实现之间的偏差。

## 五、Auto 与 Manual

### 5.1 Auto 解决什么问题

Auto 模式让程序员主要表达 Tile 数据流。Tile buffer 的部分管理、放置和同步由工具链参与完成。它适合快速验证算法和建立可移植的高层实现。

### 5.2 Manual 暴露什么能力

Manual 模式允许程序员显式控制 Tile buffer、事件和流水线交接。它适合性能调优和需要精确管理资源复用的 kernel。显式控制同时意味着程序员要负责更多正确性条件。

### 5.3 不要混淆编译宏与架构语义

仓库中的 `__PTO_AUTO__`、`__CCE_AICORE__` 和 CPU Simulator 条件编译属于实现路径。它们不是 PTO ISA 中的 Tile 数据类型，也不是所有后端都必须使用的同名机制。

阅读一个 Auto/Manual 示例时，分别记录：

- 架构层保持不变的计算语义。
- 编译器或运行时负责的资源管理。
- 只有 Manual 路径需要的地址、事件和缓冲复用规则。
- CPU Simulator 为了可运行性提供的兼容行为。

`TASSIGN.md` 和 `Event.md` 是这一部分的主要来源。

## 六、如何读一条 PTO 指令

以 `TADD` 为例，建立固定阅读表：

1. **接口形态**：公共头文件中有哪些重载。
2. **操作数角色**：目标 Tile、源 Tile、可选事件或模式参数分别是什么。
3. **有效域**：输出域由谁决定，多个输入域如何兼容。
4. **数值语义**：元素级算术、类型转换、舍入和异常如何定义。
5. **合法性**：哪些 dtype、layout、location、shape 组合可以接受。
6. **实现检查**：目标后端额外拒绝哪些组合。
7. **诊断**：非法组合应产生什么错误，如何修复。
8. **测试映射**：哪个 CPU 或 NPU 测试覆盖该行为。

这套方法可以迁移到 `TADDS`、`TSHRS`、`TROWSUM`、`TROWEXPAND`、`TMATMUL`、`TGATHER` 和通信指令。

### 6.1 四种行为类别

每条断言都应该归入以下类别：

| 类别 | 含义 | 例子 |
|---|---|---|
| 架构定义 | 所有合规实现都必须保持 | 有效域内的结果语义 |
| 实现定义 | 后端可以不同，但必须文档化 | 某目标支持的布局集合 |
| 未指定 | 规范没有承诺结果 | 未定义的有效域外值 |
| 非法 | 程序不满足约束，必须拒绝或诊断 | 不支持的 dtype/layout 组合 |

“在我的机器上能跑”只能证明某条实现路径接受了代码，不能自动证明它是可移植的架构行为。

## 七、内存搬运与布局

`TLOAD` 与 `TSTORE` 是 PTO 程序与 GM 的桥梁。学习它们时要同时看：

- `docs/zh/isa/TLOAD.md`
- `docs/zh/isa/TSTORE.md`
- `docs/zh/coding/GlobalTensor.md`
- `docs/zh/isa/conventions.md`

建议把搬运问题分成三个层次：

### 7.1 地址层

GM 起始地址、stride、偏移和对齐决定“读写哪一块内存”。

### 7.2 解释层

Tile 的 dtype、shape、layout 和 valid region 决定“如何解释这些字节”。

### 7.3 顺序层

事件、流水线和内存顺序决定“何时可以安全使用这些数据”。

只核对地址而不核对解释层，容易得到形状正确但布局错误的结果。只核对计算而不核对顺序层，容易得到偶发性的竞态。

## 八、事件、冒险与跨核屏障

### 8.1 核内事件

事件用于表达生产者和消费者之间的顺序关系。典型链路是：

```text
TLOAD 完成 -> TADD 可以读取 -> TSTORE 可以写回
```

在 Manual 模式中，应把事件看作数据依赖的显式表示，而不是简单的“等待一会儿”。

### 8.2 三类常见冒险

- RAW，消费者读取生产者尚未完成的结果。
- WAR，资源复用覆盖了仍可能被读取的旧值。
- WAW，两个写入没有定义先后，导致最终值不确定。

事件只解决它所表达的依赖。一个事件不能自动替你证明所有 buffer 复用和跨核访问都安全。

### 8.3 `SYNCALL` 不是数据可见性屏障

仓库的 `SYNCALL.md` 明确把 `SYNCALL` 定义为跨核 barrier。它负责参与者在同一点汇合，不能自动替代业务数据的 cache 刷新、GM 可见性处理或核内事件依赖。阅读 `SYNCALL` 时必须分开回答：

1. 哪些核参与 barrier？
2. 参与者是否以相同顺序、相同次数到达？
3. 业务数据在 barrier 前后是否已经满足自己的可见性要求？
4. 当前是 Hard、Soft 还是 CPU Simulator 兼容路径？

## 九、从向量到 GEMM

### 9.1 为什么 GEMM 需要专门 Tile 角色

矩阵乘不只需要两个二维数组。PTO 用 `Left`、`Right` 和 `Acc` 等位置-意图类型表达矩阵引擎的输入输出角色。它们携带的布局和形状约束比普通 Vec Tile 更严格。

### 9.2 GEMM 的最小数据流

```text
GM A -> Mat Tile -> Left Tile ─┐
                               ├── TMATMUL / TMATMUL_ACC -> Acc Tile -> 写回路径
GM B -> Mat Tile -> Right Tile ─┘
```

`docs/zh/coding/tutorials/gemm.md` 给出骨架，`docs/zh/isa/TMATMUL.md` 给出真实约束。阅读真实 GEMM 时重点检查：

- `M/K/N` 与三个 Tile 的形状关系。
- A、B、Acc 的位置类型和布局。
- K 维循环是否使用累加形式。
- Acc Tile 的有效区域和物理步长是否一致。
- 写回前是否需要 `TMOV`、布局变换或特定存储路径。
- 当前 dtype 组合和尺寸是否被目标后端接受。

### 9.3 不要把示意代码当成可移植模板

教程中的 GEMM 骨架用于解释数据流。真实 kernel 还需要结合目标后端、布局、buffer、事件和测试。凡是注释为 backend-specific 的位置，都必须回到对应指令页面和目标实现核对。

## 十、用 Row-Softmax 练习组合指令

Row-softmax 把逐元素、归约、广播和数值稳定性放进一个小案例：

```text
row_max = TROWMAX(x)
x       = x - TROWEXPAND(row_max)
x       = TEXP(x)
row_sum = TROWSUM(x)
x       = x / TROWEXPAND(row_sum)
```

学习这个案例时，不要只背五步。应检查：

- `TROWMAX` 和 `TROWSUM` 的输出形状。
- `TROWEXPAND` 的广播轴和有效区域规则。
- `TEXP`、`TDIV` 的 dtype、算法模式和后端约束。
- 边界 Tile 是否改变归约域。
- 大矩阵分块后，跨 Tile 归约是否需要额外状态。

完整示例见 `docs/zh/coding/tutorials/row-softmax.md`。Flash Attention 示例位于 `kernels/manual/common/flash_atten/`，适合在完成基础案例后学习流水线和性能调优。

## 十一、从 C++ intrinsic 走到 PTO IR

PTO 的一条计算路径可以抽象成：

```text
C++ intrinsic -> PTO IR / AS -> 合法性验证 -> 后端降层 -> 目标代码
```

`docs/zh/manual/08-virtual-isa-and-ir.md` 和 `09-bytecode-and-toolchain.md` 规定了跨层不变量：

- 操作名、操作数、结果、属性和副作用不能在转换中丢失。
- 有效区域、显式同步和内存顺序必须保持。
- 结构验证与目标合法性验证是两个层次。
- 字节码往返不要求文本逐字节相同，但应保持语义和必需元数据。

因此遇到一个编译错误时，不要只看最后一条后端报错。先判断它属于：

1. C++ 类型或模板错误。
2. 指令操作数/属性结构错误。
3. IR 结构验证错误。
4. 目标后端合法性错误。
5. 运行时同步或资源错误。

不同类别对应不同的修复位置。

## 十二、后端画像与可移植性

PTO 的跨代价值来自稳定抽象和显式差异，而不是假设所有后端完全相同。`docs/zh/manual/11-backend-profiles-and-conformance.md` 要求后端画像记录：

- 指令族和操作形式。
- dtype、layout、location、shape 组合。
- 同步与内存顺序限制。
- 实现定义行为。
- 不支持特性的诊断或回退策略。

建议把每个 kernel 的可移植性分成四层：

| 层次 | 你需要证明的内容 |
|---|---|
| 语义 | 结果符合指令定义 |
| 合法性 | 所有操作数和属性满足目标约束 |
| 顺序 | 生产者、消费者和资源复用没有竞态 |
| 性能 | tile、流水线和后端映射达到目标效率 |

CPU Simulator 适合先验证前两层中的大部分功能路径，但它不能替代目标硬件的性能和全部同步行为验证。最终结论必须包含目标、工具链版本、测试命令和结果。

## 十三、性能学习路径

性能优化应当建立在正确性之后。推荐顺序：

1. 在 CPU Simulator 跑通最小功能测试。
2. 在目标后端跑同一个 kernel，确认结果一致。
3. 观察 load、compute、store 是否有空洞。
4. 尝试双缓冲和事件重叠，确认 buffer 复用顺序。
5. 调整 Tile 形状、布局和 K 维分块。
6. 使用 profiling 或 CostModel 判断瓶颈属于 CUBE、MTE、Vector、通信还是同步。
7. 将每个调优改动绑定到可复现的测试和性能数据。

`docs/zh/coding/opt.md`、`docs/zh/costmodel-backends.md` 和 `kernels/manual/` 中的性能案例是进阶材料。性能数字必须带有硬件、输入规模、编译选项和测量方法，不能脱离环境直接比较。

## 十四、逐级实践项目

### 项目 1：单 Tile 向量加法

来源：`docs/zh/coding/tutorial.md`。要求解释四类对象和四条指令的数据流，并在 CPU Simulator 中跑通对应测试。

### 项目 2：非整除边界

来源：`docs/zh/coding/tutorials/vec-add.md`。把矩阵尺寸改成不能被 Tile 形状整除的情况，记录容量形状、有效区域和写回范围。

### 项目 3：Manual 双缓冲

来源：`docs/zh/coding/tutorials/vec-add.md`、`docs/zh/coding/Event.md`。画出两个 buffer 的生命周期，列出每次复用前必须满足的事件关系。

### 项目 4：逐条核对 TADD

来源：`docs/zh/isa/TADD.md`、`include/pto/common/pto_instr.hpp`、`tests/cpu/st/testcase/tadd/`。写出一页指令契约表，至少包含操作数、有效域、dtype、layout、诊断和测试映射。

### 项目 5：GEMM 约束矩阵

来源：`docs/zh/coding/tutorials/gemm.md`、`docs/zh/isa/TMATMUL.md`、`kernels/manual/a2a3/gemm_performance/`。分别记录架构语义、后端实现检查和性能假设。

### 项目 6：Row-Softmax

来源：`docs/zh/coding/tutorials/row-softmax.md`。验证归约、广播和边界有效区域。解释为什么先减去 row max。

### 项目 7：跨核同步审查

来源：`docs/zh/isa/SYNCALL.md`、相关 `tests/npu/` 用例。区分 barrier 到达、数据可见性和核内事件，不把三者合并成一个“同步”概念。

### 项目 8：IR 往返审查

来源：`docs/zh/manual/08-virtual-isa-and-ir.md`、`09-bytecode-and-toolchain.md`。为一个简单操作列出 C++、IR、字节码和后端验证各自应保留的信息。

## 十五、深度阅读清单

完成主线后，按以下顺序深入：

1. `docs/zh/manual/appendix-a-glossary.md`，统一术语。
2. `docs/zh/manual/appendix-b-instruction-contract-template.md`，学习写指令契约。
3. `docs/zh/manual/appendix-c-diagnostics-taxonomy.md`，学习错误分类。
4. `docs/zh/manual/appendix-d-instruction-family-matrix.md`，建立指令族全景。
5. `docs/zh/isa/README.md` 与 `manifest.yaml`，浏览全部指令。
6. `include/pto/common/pto_instr.hpp`，核对公共 API。
7. `include/pto/cpu/`，观察 CPU Simulator 如何实现可验证语义。
8. `include/pto/npu/`，比较 A2/A3、A5 和其他后端的实现检查。
9. `tests/cpu/` 与 `tests/npu/`，把每条规则映射到测试。
10. `kernels/manual/`，学习真实算子中的分块、流水线、通信和性能权衡。

## 十六、提交前审查清单

- [ ] 每个 Tile 的位置、dtype、容量形状、布局和有效区域已写清。
- [ ] 每个 GM 视图的地址、shape 和 stride 已核对。
- [ ] 每条指令的操作数和目标后端支持已查过指令页面。
- [ ] 有效区域外的行为没有被无依据地假设。
- [ ] Auto 与 Manual 的资源管理边界已区分。
- [ ] RAW、WAR、WAW 和跨核 barrier 已分别分析。
- [ ] CPU Simulator 通过了功能测试。
- [ ] 目标后端通过了对应测试。
- [ ] IR/字节码转换没有丢失属性、顺序或内存副作用。
- [ ] 性能结论附带硬件、版本、输入规模和测量方法。

## 参考入口

- [中文文档导航](README.md)
- [快速上手](coding/tutorial.md)
- [PTO 虚拟 ISA 手册](PTO-Virtual-ISA-Manual.md)
- [逐条指令参考](isa/README.md)
- [测试说明](../../tests/README.md)
- [根目录 README](../../README.md)
