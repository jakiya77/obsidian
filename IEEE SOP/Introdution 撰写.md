## 参考文献阅读整理

### 一、各部分引用了多少篇参考文献

**同一部分内，同一篇文献重复出现只算 1 篇；连续编号展开计算，例如 `[9]–[11]` 算 3 篇。**

| 引言部分                  | P1 宽带 MU-MIMO | P2 离散 6DMA | P3 宽带 FAS | P4 MA 基站 | P5 宽带 MA | P6 安全全双工 |     |
| --------------------- | ------------: | ---------: | --------: | -------: | -------: | -------: | --- |
| **宏观大背景**             |             3 |         11 |         0 |       13 |        4 |        4 |     |
| **技术引入与铺垫**           |            14 |          4 |        16 |        5 |       16 |        5 |     |
| **相关工作 Related work** |             5 |          4 |        11 |       10 |       29 |       21 |     |
| **现有不足、研究动机与本文切入点**   |             5 |          4 |        20 |       12 |       27 |        5 |     |
| **本文贡献与结果概述**         |             1 |          7 |         0 |        0 |        0 |        0 |     |
| **文章结构安排**            |             0 |          0 |         0 |        0 |        0 |        0 |     |
| **引言正文去重总数**          |        **26** |     **22** |    **46** |   **27** |   **44** |   **31** |     |
| **计入引言脚注后的去重总数**      |        **26** |     **22** |    **47** |   **27** |   **45** |   **31** |     |

单位：篇。

**注意：各部分的数量不能直接相加得到全篇总数。**同一篇文献可能在技术介绍、相关工作和研究不足中反复出现，各部分分别计入，但统计全篇时只算一次。例如，P1 的文献 `[22]` 同时出现在相关工作和贡献部分，全篇仍只算 1 篇。

脚注带来的差别是：P3 的脚注新增了正文没有引用的 `[45]`；P5 的脚注新增了 `[12]`。P4 的文献对照表没有增加正文之外的新文献。

### 二、把字数和引用数量

|论文|刊物／年份|论文标题|背景＋技术铺垫|相关工作|本文贡献|**整篇引言合计**|
|---|---|---|--:|--:|--:|--:|
|**P1**|**IEEE TCOM／2026**|MA WB MU MIMO 性能|693 字／16 篇|392 字／5 篇|407 字／1 篇|**2,284 字／26 篇**|
|**P2**|**IEEE JSAC／2025**|6D MA|662 字／15 篇|361 字／4 篇|527 字／7 篇|**2,090 字／22 篇**|
|**P3**|**IEEE JSAC／2026**|WB FAS 信道估计|276 字／16 篇|316 字／11 篇|491 字／0 篇|**1,789 字／46 篇**|
|**P4**|**IEEE TWC／2024**|MA MU P W power|451 字／18 篇|876 字／10 篇|486 字／0 篇|**2,158 字／27 篇**|
|**P5**|**IEEE TWC／2024**|MA WB 性能|747 字／20 篇|1,209 字／29 篇|445 字／0 篇|**2,574 字／44 篇**|
|**P6**|**IEEE TWC／2025**|MA 安全 mu 通信|446 字／9 篇|728 字／21 篇|474 字／0 篇|**2,096 字／31 篇**|
|**Mine**|在撰稿|**MA 宽带鲁棒抗干扰接收**|**315 字／11 篇**|**427 字／14 篇**|**553 字／0 篇**|**1,295 字／25 篇**|

Mine 按去除重复综述后的版本统计，引用按文献去重。**553 词**包含研究动机的 160 词和贡献条目的 393 词。计入末尾的 _Notation_ 后，引言合计 **1,333 词**。

- **TCOM**：_IEEE Transactions on Communications_。
- **JSAC**：_IEEE Journal on Selected Areas in Communications_。
- **TWC**：_IEEE Transactions on Wireless Communications_。
### 三、具体的问题描述和引出部分

#### P1｜MA 宽带多用户 MIMO 性能评估

**刊物：IEEE TCOM，2026**  
**标题：可移动天线阵列在宽带多用户 MIMO 系统中的性能评估**

这篇的动机分布在三处，以下分别摘录。

##### ① 前置动机：实际代价与收益的场景依赖性

> 这种灵活性也有相应代价。实际 MA 系统需要电机、执行器等专用定位硬件、精确校准以及足够准确的信道状态信息（CSI），才能取得可观的性能收益。与固定阵列相比，这些要求增加了硬件复杂度、功耗和时延。此外，天线移动会改变信道实现，连续获取所有候选天线位置的瞬时 CSI 仍有困难。实际系统在离散的测量和报告时刻获取或更新 CSI，报告可以是周期性、半持续性或非周期性的，因此每个候选位置的 CSI 并非连续可用。在慢变或准静态环境中，可以利用离散更新的 CSI 或统计信道信息，在较长时间尺度上优化天线配置。这也为预测式信道估计提供了动机，并可减少实时移动的需要。可以在可达和速率的对数项前乘以一个小于 1 的系数来计入这些开销；其数值取决于具体实现，留待未来研究。以上限制意味着 MA 的收益具有场景依赖性。例如，在可分辨路径少、用户移动有限的稀疏或视距主导环境中，信道的时空变化可能很小，天线移动带来的性能改善未必足以抵偿其相对于良好固定阵列设计的额外复杂度。因此，评估 MA 的潜力，需要弄清它在何种信道、阵列几何和系统配置下优于固定阵列，以及优势有多大。

##### ② 相关工作后的缺口：缺少对多种实际因素的统一分析

> 尽管已有研究取得了上述结果，许多工作仍集中于特定配置，例如理想窄带条件、固定的接收机结构、视距（LoS）传播环境 [23]，或者只研究上行 [24]、[25] 或下行传输 [26]、[27]。多数研究也没有在同一实际宽带系统中综合分析硬件损伤、非线性处理和不同双工方式，即时分双工（TDD）与频分双工（FDD）。因此，MA 的性能收益如何共同取决于带宽、传输方向、处理方式和双工方式，以及实际部署中的硬件失真是否最终会形成共同的速率上限、从而限制 MA 相对于固定阵列的优势，仍有待厘清。

##### ③ 本文切入：建立统一的宽带多用户分析框架

> 基于上述问题，本文在一个面向实际多用户宽带 OFDM 系统的统一框架中研究 MA。我们分别建立上行和下行在线性、非线性处理下的分析模型，显式计入硬件损伤，并考虑 TDD 与 FDD 的运行特点。主要贡献如下。

#### P2｜离散位置与旋转的 6DMA

**刊物：IEEE JSAC，2025**  
**标题：通过离散位置与旋转优化增强六维可移动天线无线网络**

##### ① 研究动机：连续可调的理想假设与实际离散运动之间的差距

> 文献 [12] 作了一个相当理想化的假设：所有面板的三维位置与姿态都可连续调整，从而获得最大的移动灵活性和容量增益。实际面板需要由步进电机等机械装置驱动，位置和姿态往往只能按电机规定的离散步长调整，连续控制难以实现。相对于连续调整，离散位置和姿态限制了面板可用于自适应的空间自由度，因而会造成容量损失。为了在这一限制下尽可能提高 6DMA 基站的网络容量，联合选择面板的三维位置与三维姿态就更加重要，这也是本文的研究动机。

##### ② 本文切入：离散配置，以及统计信道信息已知和未知两种情形

> 本文研究一种新的 6DMA 系统。基站配有多个有限尺寸的天线面板，例如均匀面阵（UPA）。各面板可以独立调整三维位置与姿态，两者均从预定义离散集合中选择。已有 FA 工作（例如 [16]–[18]）通常假设瞬时 CSI 已知，或通过信道估计优化天线移动。本文则仅依据网络中用户的统计信道信息设计面板位置与姿态。这些信息可能预先可用，例如已长期积累用户信道数据；也可能无法预先获得，例如基站刚刚部署，或区域内的用户分布突然改变。因此，本文分别研究用户统计信道信息已知和未知时，如何优化面板三维位置与姿态以最大化平均网络容量。主要贡献如下。

#### P3｜宽带 FAS 信道估计与空间均衡

**刊物：IEEE JSAC，2026**  
**标题：宽带流体天线系统中的频率–空间信道估计与空间均衡**

##### ① 首先提出：完整 CSI 的获取需求与宽带重构困难

> 已有 FAS 研究在很大程度上依赖对各可行天线位置 CSI 的全面获取 [17]–[19]。由于天线可在有限孔径内连续移动，为充分发挥其性能，需要掌握任意位置的 CSI，或掌握大量间隔小于半波长的预设采样点的 CSI。近年来，CSI 获取采用了阵列处理 [20]、数据驱动方法 [21]、贝叶斯学习 [22] 和压缩感知 [23] 等信号处理技术。这些方法利用 CSI 的内在特征，包括统计规律、稀疏结构，以及空间、频率和时间维度之间的相关性。其中多数工作针对辐射单元位置固定、间距通常为半波长的场景。对于宽带 FAS，需要由稀疏的空间和频率观测重构高维频率–空间信道，获取完整 CSI 的难度进一步增加。

##### ② 在综述窄带方法后，收束已有研究的适用范围

以下是相关工作段落的**末句摘录**：

> 值得注意的是，上述研究集中于窄带 FAS，仅在空间域进行信道估计与重构。

##### ③ 展开宽带问题的具体困难，并引出本文框架

> 宽带 FAS 的信道估计还要处理频率这一维度。特别是在多径传播显著的环境中，无线信道往往同时具有频率选择性和空间选择性 [35]、[36]。已有工作也研究过多域联合稀疏信道估计，包括时延–多普勒域 [37] 和时延–多普勒–角度域 [38]。其基本思路是在 CS 框架内利用联合域稀疏性恢复参数。然而，宽带 FAS 与传统稀疏恢复的一个根本差异在于：受限孔径与端口过采样共同导致字典高度相干。也就是说，在波数域必须采用非正交基或相干字典表示信道 [39]–[41]。这种相干性会在稀疏域中引起明显的能量泄漏与参数模糊，宽带 FAS 信道由此呈现组稀疏结构。尽管已有组稀疏压缩感知方法 [42]–[44]，例如组正交匹配追踪（GOMP），其理论恢复对象主要是时延–波数域中的稀疏系数，而本文关注的是频率–空间域中的信号本身 [39]。此外，窄带 FAS 可以通过移动天线减轻深衰落；在宽带系统中，移动天线后，深衰落可能转移至频带内的其他频率。¹ 因此，传统位置优化方案难以消除整个带宽内的深衰落 [17]、[29]、[46]、[47]。这一局限促使我们提出宽带 FAS 空间均衡方法，以构成完整的频率–空间信道估计与空间均衡框架。

**上述段落附带的脚注：**

> ¹ 原文脚注：与传统窄带系统相比，宽带通信中的频率–空间耦合带来了更多挑战。在时延扩展明显、存在丰富多径的环境中，传统半波长阵列难以有效缓解带内多处深衰落，对增益低至噪声底以下的子载波尤其如此。空间位移与路径传播时延在电磁意义上的对应关系表明，亚波长量级的天线位置调整即可显著改变多径叠加格局 [45]。FAS 通过在紧凑孔径内实时调整天线位置，可以比固定宽带阵列获得额外的空间分集。

##### ④ 接入贡献列表

> 如图 1 所示，本文从以下三个方面研究上述问题。

#### P4｜MA 基站的多用户上行联合设计

**刊物：IEEE TWC，2024**  
**标题：配备可移动天线基站的多用户通信：天线位置、接收合并与功率控制的联合设计**

##### 在同一段内完成：指出空缺、解释联合设计需求、明确优化目标

> 然而，上述工作 [15]–[21]、[24]、[25] 均未研究在基站部署位置连续可调的 MA，以改善多用户上行通信性能。因此，如何利用基站侧多根位置连续可调的 MA 同时服务所有用户，仍有待解决。此外，为保证多用户上行通信的公平性，还需要妥善设计基站的多天线接收合并和每个用户的发射功率。尽管基站接收合并与用户发射功率控制已有丰富研究 [26]–[28]，这些工作考虑的均是传统 FPA 系统，其结果难以直接用于通过位置优化改变信道的 MA 系统。为此，我们研究一种多用户上行基站架构：基站部署多根位置连续可调的 MA，同时服务多个各配备单根 FPA 的用户。具体而言，我们联合优化基站 MA 位置、接收合并和不同用户的发射功率，最大化所有用户中的最低可达速率。主要贡献如下。

#### P5｜MA 宽带通信性能分析与优化

**刊物：IEEE TWC，2024**  
**标题：可移动天线辅助宽带通信的性能分析与优化**

##### 从已有窄带研究直接引出宽带性能问题

> 值得指出的是，上述研究 [6]、[7]、[9]、[10]、[18]、[23]–[40]、[43]–[46] 主要关注平坦衰落条件下的窄带 MA 系统设计。对于频率选择性衰落下的一般宽带通信，利用 MA 可以获得多大的性能改善，当时的研究仍十分有限。为此，本文研究 MA 辅助宽带通信的信道建模、性能分析与性能优化。主要贡献如下。

#### P6｜MA 安全全双工多用户通信

**刊物：IEEE TWC，2025**  
**标题：可移动天线辅助的安全全双工多用户通信**

##### ① 对接两类已有研究的局限，解释全双工系统中的困难与 MA 的作用

> 如前所述，已有 MA 辅助安全通信工作主要限于半双工模式，难以为上下行用户同时提供全面保护。另一方面，已有安全全双工系统采用固定天线，限制了空间自由度的利用，其结果无法直接应用于通过天线位置优化重构信道的 MA 系统。MA 相对于传统 FPA 在增强信号功率、抑制干扰和灵活波束成形方面具有优势 [11]、[31]。与半双工相比，全双工系统还存在功率远高于感兴趣信号（SoI）的自干扰（SI）[32]。因此，应通过移动天线选择能降低自干扰信道增益、提高期望信号信道增益的位置，以抑制自干扰并增强期望信号。此外，MA 阵列可重构几何以形成多个波束，在目标方向提供高阵列增益，在非期望方向提供低增益 [18]。这有助于减轻多用户干扰及人工噪声干扰，进而提高安全性能。当时，针对 MA 辅助安全全双工多用户系统的设计仍有待研究。

##### ② 本文切入：利用 MA 的位置可重构性改善全双工安全性能

> 为此，本文首次探讨 MA 辅助全双工系统的物理层安全。相较于文献 [15] 等已有半双工 MA 多址系统，全双工既可提高频谱效率，又可保护上下行传输。我们希望进一步利用 MA 位置的可重构性改善全双工多用户系统的安全性能。主要贡献如下。
#### 三、几个值得留意的地方

**1．大背景篇幅短，也可能集中引用很多文献。**

例如，P4 的宏观背景只有 **166 字**，却引用了 **13 篇**；P2 为 **278 字、11 篇**。它们采用成组引用来支持 MIMO、超大规模阵列等技术发展背景，没有逐篇展开介绍。因此，引用数量较多不一定意味着需要写很长。

**2．P5 的研究动机只有 103 字，却引用了 27 篇，这些都是前文已经介绍过的文献。**

它在指出“上述研究主要关注窄带系统”时，集中重新引用相关文献。因此，**这 27 篇是在支持对已有研究范围的概括，没有新增 27 篇文献**。P2 也类似：相关工作和研究动机各引用 4 篇，实际上是同一组 `[12]、[16]–[18]`。

**3．相关工作写得长，不一定覆盖更多文献。**

P4 的相关工作为 **876 字、10 篇**，包含贡献之后对已有方案的进一步比较；P6 则是 **728 字、21 篇**。前者对部分文献讨论得更充分，后者覆盖的文献更多。参考写法时，除了看篇数，还要看每篇文献承担什么论证作用。

**4．贡献部分通常引用较少，但也有例外。**

这六篇里，P3–P6 的贡献部分都没有引用，P1 引用 **1 篇**，用于与最接近的工作比较；P2 引用 **7 篇**，涉及其扩展的系统模型、采用的方法及相关应用。可以看出，贡献部分是否引用，取决于是否需要交代方法来源或明确与已有工作的关系。


### 四、参考文献中的英文表达

#### 一、常见连词

下表按**使用该表达的论文篇数**统计，同一篇出现多次只计一次。后面的英文例句都是结合你的论文新写的。

| 原文中的表达                              | 出现篇数 | 通常用来做什么                |
| ----------------------------------- | ---: | ---------------------- |
| `however`                           |  6/6 | 在已有方法或结论后，引出一个具体限制     |
| `specifically`                      |  6/6 | 将前一句的概括落实到具体模型、操作或结果   |
| `while`                             |  6/6 | 表达两个同时成立的事实，或说明两者之间的差异 |
| `by exploiting ...`                 |  5/6 | 说明某项改善利用了哪种物理性质或数学结构   |
| `we propose ...` 或 `we develop ...` |  5/6 | 引出作者提出的方法或算法           |
| `by jointly + 动词-ing`               |  4/6 | 说明通过联合调整哪些变量来实现目标      |
| `subject to ...`                    |  4/6 | 交代优化变量必须满足的约束          |
| `to maximize ...`                   |  4/6 | 明确写出优化目标               |
| `in particular`                     |  3/6 | 从一般结论中挑出一个值得强调的情形      |

其中最适合你的是 **`while`**。你反复想讲清楚的“权值可以逐频点调整、位置必须全带共用”，用一个句子就能写清：

> **While the receive combiner can be optimized separately at each frequency, all frequencies share the same antenna positions.**

这句话适合放在第五段。_While_ 后面的两个分句采用相同的频率视角，读者可以直接看到两个设计变量的区别。

#### 二、最适合你的六种句法结构

| 写作目的                    | 可复用的句法                                                                        | 具体文献中的同类写法                                                                                                                                                                                                                                                                                             | 用你的论文内容仿写                                                                                                                                                                                     |
| ----------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. 解释物理机制**           | `By doing X, A can do Y.`                                                     | **直接对应。** Zhu 等，p. 18653，引言开头：“**By leveraging the spatial diversity, the MA position optimization can boost the desired signal power** ...” 作者先用 `By + -ing` 写明利用了什么机制，主句再交代它能带来什么变化。[doi.org](https://doi.org/10.1109/twc.2024.3471698?utm_source=chatgpt.com)                                       | _By adjusting the antenna positions, the receiver can alter the relative phases of the jamming paths at each antenna._                                                                        |
| **2. 综述某篇工作的做法**        | `The authors in [X] modeled A and jointly optimized B and C to minimize D.`   | **句法对应，动词有替换。** Ding 等，p. 2389，综述下行 MA 工作时写道：“**modeled the motions of MAs as discrete movements and jointly optimized** ... **to minimize the total transmit power**.” 先交代前人怎样建模，再写优化变量和目标。我上一版用了 `considered`，这里原文用的是 `modeled`。[arxiv.org](https://arxiv.org/abs/2407.10393?utm_source=chatgpt.com) | _Zheng et al. considered a multiuser MISO-OFDM downlink and jointly optimized the antenna positions and per-subcarrier beamformers to maximize the average rate._                             |
| **3. 从已有研究引出问题**        | `It remains unclear how X depends on Y.`                                      | **主句直接对应。** Irshad 等，p. 16043，在相关工作末尾写道：“**it remains unclear how the performance gains of MA systems depend jointly on** ...” 原文用 `how ... depend jointly on ...` 点出尚未厘清的因素。上一版末尾的 `when Z` 是我为你的“全带共用几何”条件加的。[doi.org](https://doi.org/10.1109/TCOMM.2026.3745149?utm_source=chatgpt.com)            | _It remains unclear how errors in the path DOAs affect the choice of antenna positions when all frequencies share the same array geometry._                                                   |
| **4. 说明同一设计在不同条件下效果不同** | `X improves A under one condition while offering less benefit under another.` | **借用对照句法。** Irshad 等，p. 16044，贡献段用“**while offering limited benefits in lightly loaded or distortion-limited regimes**”承接前半句的性能收益。作者对比的是不同运行条件。我把这个 `while + -ing` 结构用于解释你论文中不同频点之间的取舍。[doi.org](https://doi.org/10.1109/TCOMM.2026.3745149?utm_source=chatgpt.com)                                    | _Moving an antenna may improve interference suppression at one frequency while increasing residual interference at another._                                                                  |
| **5. 一句话交代变量和优化目标**     | `A and B are jointly optimized to maximize C.`                                | **原文是被动语态。** Xiao 等，p. 19745，第一条贡献：“**are jointly optimized to maximize the minimum achievable rate among users**.” 这句与你最接近，因为它同时交代了**联合优化**和**最大化最低性能**。你写自己的贡献时可改用主动语态 `We jointly optimize ...`。[arxiv.org](https://arxiv.org/abs/2308.09512?utm_source=chatgpt.com)                                | _We jointly optimize the antenna positions and per-frequency receive combiners to maximize the worst-case output SINR over the sampled frequencies and admissible combinations of path DOAs._ |
| **6. 同时报告性能和计算开销**      | `The method maintains X while reducing Y by Z.`                               | **原文有双指标写法。** Dong 等，p. 1245，算法贡献中写道：“**maintains around 80% of optimal performance on average while reducing computation time by two orders of magnitude**.” 上一版的 `from ... to ..., with ...` 是我的改写。如果你想学这篇的句法，右边这版更贴近原文。[arxiv.org](https://arxiv.org/abs/2503.02004?utm_source=chatgpt.com)         | _CAFO achieves a median worst-case SINR within 0.04 dB of the all-frequency SQP baseline while reducing the median design time by approximately 65%._                                         |


这里有三个值得专门记的语法细节。

**① `By doing ...` 的动作要和主句主语对得上。**  
上面的 _By adjusting the antenna positions, the receiver can ..._ 很自然，因为调整阵元位置的是接收机。如果主语换成 _the relative phases_，用 _Adjusting the antenna positions changes the relative phases ..._ 更直接。你写物理机制时，后一种尤其好用：**让物理动作作主语，让物理结果作宾语。**

**② `over`、`under`、`subject to` 在优化句里各有用途。**  
你的文章恰好会同时用到三个：

- `over the sampled frequencies and admissible DOAs`：说明**在哪个集合上取最坏值**。
- `under bounded DOA uncertainty`：说明**研究在哪种信息条件下进行**。
- `subject to aperture and minimum-spacing constraints`：说明**位置变量必须满足哪些约束**。

**③ 综述前人用过去时，陈述本文的方法通常用一般现在时。**  
例如，_Zheng et al. jointly optimized ..._ 讲一篇已发表论文实际做了什么。轮到自己的贡献，写 _We formulate ..._, _We derive ..._, _We develop ..._。介绍物理事实也用现在时，例如 _All frequencies share the same antenna positions._

#### 三、你这篇论文最有用的动词和搭配

这六篇论文的遣词有一个很实际的特点：**不同的研究动作配不同的动词。** 你的贡献里有建模、等价变换、推导、算法和实验，正好可以分别落到具体动词上。


|你想表达的意思|推荐搭配|具体文献中的同类写法|用你的论文内容仿写|
|---|---|---|---|
|**1. 把某个物理量建模为另一组变量的函数**|`model A as a function of B`|**直接对应。** Xiao 等，p. 19745：“**model the multiple-access channel (MAC) as a function of the antenna position vector (APV)**”。作者直接把信道放在 `model` 后面，把决定信道的变量放在 `as a function of` 后面。[arxiv.org](https://arxiv.org/abs/2308.09512?utm_source=chatgpt.com)|_We model the jamming channel as a function of frequency, antenna positions, and the directions of arrival of the jamming paths._|
|**2. 在模型中考虑某种物理效应**|`account for X`|**直接对应。** Irshad 等，p. 16043：“**explicitly accounting for hardware impairments**”。`account for` 后面接模型所考虑的具体效应。[doi.org](https://doi.org/10.1109/TCOMM.2026.3745149?utm_source=chatgpt.com)|_The channel model accounts for the coherent superposition of signals arriving along different paths from the same jammer._|
|**3. 刻画某个因素对性能的影响**|`characterize the impact of X on Y`|**直接对应。** Irshad 等，p. 16043，用“**characterize the impact of** ... **on the MA effectiveness**”概括对用户负载、信道条件和双工方式的分析。[doi.org](https://doi.org/10.1109/TCOMM.2026.3745149?utm_source=chatgpt.com)|_We characterize the impact of DOA uncertainty on the worst-case output SINR across the band._|
|**4. 建立优化问题**|`formulate an optimization problem to maximize X`|**直接对应。** Shao 等，p. 675：“**we formulate a new optimization problem**”。作者接着交代优化目标、位置与旋转变量，以及离散移动约束。[arxiv.org](https://arxiv.org/abs/2403.17122?utm_source=chatgpt.com)|_We formulate an optimization problem to maximize the worst-case output SINR over the sampled frequencies and admissible path DOAs._|
|**5. 将原问题等价改写为另一种形式**|`reformulate X as Y`|**核心句法直接对应。** Dong 等，p. 1245：“**We reformulate the max-min antenna position optimization of SE as a mixed-integer linear programming (MILP) problem**”。原文用的是 `reformulate ... as ...`。你文中的“等价”来自自己的数学推导。[arxiv.org](https://arxiv.org/abs/2503.02004?utm_source=chatgpt.com)|_Under the unit-gain constraint and for a common desired-signal power across frequencies, maximizing the worst-case SINR is equivalent to minimizing the worst-case output interference-plus-noise power._|
|**6. 推导目标值的上下界**|`derive an upper bound on X` / `derive upper and lower bounds on X`|**原文给出单侧界。** Zhu 等，p. 18655：“**an upper bound on the OFDM achievable rate is derived in closed form**”。值得记的是介词 `on`。你推导了两个方向的界，因此用复数 `bounds`。[doi.org](https://doi.org/10.1109/twc.2024.3471698?utm_source=chatgpt.com)|_For each frequency, we derive upper and lower bounds on the optimal value of the robust combining subproblem._|
|**7. 在阵元位置给定时**|`for a given array geometry`|**直接对应。** Xiao 等，p. 19745：“**for a given APV**”。作者先固定天线位置向量，再交代内层优化哪些变量。这和你文章的内外层关系很接近。[arxiv.org](https://arxiv.org/abs/2308.09512?utm_source=chatgpt.com)|_For a given array geometry, the robust receive combiners can be optimized independently across frequencies._|
|**8. 找出可能决定最坏性能的频点**|`identify the frequencies that may determine X`|**借用句法。** Irshad 等，p. 16044，用“**we identify both the operating regimes in which** ...”引出天线移动收益较大和较小的工况。可借鉴的是 `identify + 对象 + 定语从句`。识别最坏频点是你自己的算法任务。[doi.org](https://doi.org/10.1109/TCOMM.2026.3745149?utm_source=chatgpt.com)|_We use the bounds to identify the frequencies that may determine the full-band worst-case cost at the current geometry._|
|**9. 筛除无需精确求解的频点**|`screen out frequencies that ...`|**CAFO 的技术表述。** 在核对的六篇引言中，未找到用 `screen out frequencies` 描述这一判据的原句。这里用 `screen out` 指排除，第 8 行的 `identify` 指识别仍需关注的对象。|_CAFO screens out a frequency if its upper bound lies below the lower bound at another frequency for the same array geometry._|
|**10. 给出位置更新的充分条件**|`establish a sufficient condition for ...`|**按你的推导选词。** 六篇引言中未找到直接对应的位置更新句。这里用 `sufficient` 很重要，因为满足该条件就可以确认代价下降，条件未满足时则仍可能下降。|_For the finite set of design scenarios, we establish a sufficient condition under which a trial geometry reduces the full-band worst-case cost._|
|**11. 降低接收性能对角度误差的敏感性**|`reduce the sensitivity of X to Y`|**针对本文的表达。** 六篇引言中未找到直接对应的 `reduce sensitivity to DOA errors`。Xiao 等讨论不完美 CSI 时，另一种实际用法是“**performance degradation**”。前者强调敏感性，后者强调误差造成的性能损失。[arxiv.org](https://arxiv.org/abs/2308.09512?utm_source=chatgpt.com)|_The robust design aims to reduce the sensitivity of the output SINR to errors in the estimated path DOAs._|
|**12. 量化计算时间的减少**|`reduce X by ...` / `reduce X from A to B`|**`by` 有直接出处。** Dong 等，p. 1245：“**reducing computation time by two orders of magnitude**”。`by` 后接降幅。你同时有基线和 CAFO 的实测时间，用 `from ... to ...` 可以交代起点和终点。[arxiv.org](https://arxiv.org/abs/2503.02004?utm_source=chatgpt.com)|_Compared with all-frequency SQP, CAFO reduces the median design time by approximately 65%, from 8.25 to 2.93 s._|

用在你的**第二条贡献**里，第 6、7、9 行可以直接连成三句。这样既沿用了参考文献的英语习惯，又把 CAFO 的判据写得足够具体：

特别值得区分的是 **`formulate`、`derive` 和 `develop`**。写你的三项技术工作时，可以直接用 _We formulate the robust design problem. We derive per-frequency bounds. We develop an algorithm that uses these bounds to screen frequencies and evaluate trial geometries._ 这三个动词已经让读者看清了你分别做了什么。

#### 四、把这些写法用在你的贡献段

如果把刚才的中文贡献写成英文，我建议算法这一条这样落笔：

> **We develop CAFO to reduce the cost of full-band antenna position optimization. For a given array geometry, we derive upper and lower bounds on the optimal worst-case interference-plus-noise power at each frequency. If the upper bound at one frequency lies below the lower bound at another, the former cannot determine the full-band objective at that geometry. CAFO uses this criterion to select the frequencies that require accurate inner solves. The bounds also provide a sufficient condition for accepting a trial geometry when the inner problems are solved inexactly.**

这段最值得学的是第三句的 **`If ..., the former cannot ...`**。你的算法有一个可以说清、可以验证的数学判据。把判据直接写出来，读者自然就能理解为什么可以筛频，以及为什么筛选结论只对**当前几何**成立。


