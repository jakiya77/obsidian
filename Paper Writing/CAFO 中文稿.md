---
title: DOA 不确定性下可移动天线辅助的鲁棒宽带抗干扰接收设计
tags:
  - 可移动天线
  - 宽带抗干扰
  - 鲁棒优化
  - CAFO
status: draft
---

# DOA 不确定性下可移动天线辅助的鲁棒宽带抗干扰接收设计

> [!abstract] 摘要
> 可移动天线（Movable Antennas, MAs）使接收机能够调整阵列几何构型，从而提升干扰抑制性能。现有关于可移动接收天线抗干扰的研究主要集中在窄带信道。在宽带多径信道中，路径时延的差异会导致干扰分量的相对相位随频率变化。因此，在某一频率下能够有效抑制干扰的阵列构型，在另一频率下可能会留下显著的残余干扰。干扰路径波达方向（DOA）估计误差的存在，进一步增加了在整个频带内选择公共阵列构型的难度。针对这一问题，本文提出了一种面向有界干扰路径 DOA 误差的宽带盲/上行通信鲁棒 MA 辅助接收机设计。我们联合优化全频带共享的天线位置以及各频点的接收合并权值，目标是在所有采样频点与 DOA 设计场景的组合下，最大化最坏情况输出信干噪比（SINR）。在给定阵列构型时，鲁棒合并问题可在各频点间独立求解。为了降低位置优化过程中反复求解这些内层子问题的计算开销，本文提出了认证活跃频点优化（Certified Active-Frequency Optimization, CAFO）算法。CAFO 利用逐频点的原对偶界识别在当前构型下可能决定最坏情况代价的频点，并利用全频带界验证试验构型是否满足充分下降条件。仿真结果表明，全频带位置优化比中心频点位置优化获得了更高的平均最坏情况输出 SINR；与全频点序列二次规划（SQP）相比，CAFO 在取得相近最坏情况输出 SINR 的同时，显著缩短了设计时间。

---

## 1. 引言

第六代（6G）及未来无线网络需要在有限的时频资源下，为日益增多的设备提供可靠、高速的宽带接入。在上行链路中，配备多天线的基站（BS）可以利用不同用户空间响应的差异，分离在相同时频资源上传输的用户，从而实现多用户多输入多输出（MU-MIMO）接收。增加天线阵元数量可以提供更多的空间自由度用于信号分离，但在全数字阵列中，这同时需要更多的射频链路并增加基带处理负担，从而推高硬件成本与功耗 `[irshad2026wideband]`。空间滤波是无线网络中抑制干扰的一种有效途径 `[pirayesh2022survey]`。在天线阵元数量固定的情况下，接收机可以自适应调整合并权值以抑制干扰 `[frost1972algorithm]`，例如面向大规模 MIMO 上行链路的抗干扰接收机 `[do2018jamming]` 以及毫米波大规模 MIMO 网络中基于方向的干扰检测与抑制 `[bagherinejad2021direction]`。然而，在固定阵列中，如果期望信号与干扰具有相似的空间响应，衰减干扰的合并权值往往也会同时衰减期望信号。

可移动天线（MAs）允许接收机在保持阵元数量不变的前提下，根据传播与干扰环境调整阵列几何构型 `[zhu2024opportunities, zhu2026tutorial]`。每个阵元可在有限区域内移动；移动阵元会改变各传播路径在该阵元处的相位，进而改变期望信号与干扰的空间响应 `[zhu2024model, ning2025architectures]`。相关技术还包括流体天线系统（FASs），其通过在不同接收端口间切换以利用不同位置的衰落差异 `[wong2021fluid, wong2022fama]`，以及可重构智能表面（RISs），其通过调整表面响应来改变传播信道 `[irshad2026wideband]`。对于 MA 接收机而言，能够使期望信号与干扰更易于区分的几何构型，可以让合并器更有效地抑制干扰。选择此类构型需要比较不同候选位置的接收性能；在基于模型的设计中，这种比较依赖于接收机所获取的信道状态信息（CSI）。

### 1.1 相关工作

在完美 CSI 条件下，已有大量研究探讨了窄带与宽带 MA 系统的天线位置优化。在窄带场景下，Ma 等人刻画了通过优化天线位置可实现的 MIMO 信道容量 `[ma2024capacity]`；天线位置与波束成形权值的联合设计也被用于在期望方向保持阵列增益的同时在干扰方向形成零陷 `[zhu2023null]`，以及形成多波束 `[ma2024multibeam]`。针对多用户上行接收，Xiao 等人联合优化了基站天线位置、接收合并权值与用户发射功率，以最大化用户间的最小可达速率 `[xiao2024uplink]`。在宽带系统中，所有子载波共享相同的天线位置，因此位置优化必须统筹考虑各子载波的信道响应。Zhu 等人联合优化了收发天线位置与子载波功率分配，以最大化频率选择性信道上的可达速率 `[zhu2024wideband]`；针对多用户 MISO-OFDM 下行链路，Zheng 等人联合优化了所有子载波共享的天线位置与各子载波的发射波束成形器，以最大化平均速率 `[zheng2026ofdm]`。

当用于天线定位的 CSI 不完美时，现有研究主要采取两种思路。第一种是先估计信道，再基于估计结果选择天线位置。在 MA 系统中，可以利用少量位置的测量值估计多径参数，进而重构天线可移动区域内其他候选位置的信道 `[ma2023cs, xiao2024cs]`；在宽带系统中，这种重构还需覆盖跨子载波的频率响应 `[xiao2026widebandcs]`。例如，Dong 等人利用重构的频空信道响应，在宽带 FAS 中选择接收端口以最大化最弱子载波的信道增益 `[dong2026wbfasspatial]`。第二种思路是在优化天线位置时显式考虑 CSI 的不确定性。对于固定阵列，经典的鲁棒波束成形研究已针对期望阵列响应的不确定性进行了深入探讨 `[vorobyov2003robust, li2003capon, lorenz2005robust]`。对于 MA 系统，Ma 等人在 MISO 天线位置优化中考虑了范数有界和随机 CSI 误差 `[ma2025robust]`，Ni 等人将角度不确定性引入了多用户下行资源分配 `[ni2026angular]`。关于接收端 MA 抗干扰的研究则探索了基于学习的干扰抑制以及天线位置与接收波束成形的联合优化 `[tang2025jamming, chen2026unified]`。

与本文最密切相关的两项研究探讨了不完美干扰信息下的 MA 接收机抗干扰：Su 等人利用神经网络根据不完美的干扰 DOA 估计值选择天线位置，并在所选位置应用迫零（ZF）合并 `[su2026jamming]`；Chen 等人考虑了未知干扰信道，利用当前天线位置接收信号的样本协方差矩阵更新位置并计算最小方差无失真响应（MVDR）合并权值 `[chen2026ptrso]`。上述两项研究均采用窄带阵列模型。对于宽带接收机，当干扰路径的 DOA 存在不确定性时，如何选择一个在全频带内均能支持有效抗干扰的公共阵列构型仍是一个亟待解决的问题。

### 1.2 研究动机与主要贡献

在宽带接收中，来自同一干扰源的不同路径信号在阵列处相干叠加，路径时延差异使得它们的相对相位随频率变化。同时，路径 DOA 误差也会影响天线移动时对各路径空间相位的预测。因此，在估计 DOA 下于某一频点具有较低残余干扰的阵列构型，在实际 DOA 或其他频点下可能表现出较弱的干扰抑制能力。尽管接收机可以在各频点独立调整合并权值，但所有频点共享同一物理阵列——移动阵元以改善某一频点的干扰抑制，可能会使另一频点的接收对 DOA 误差更加敏感。本文考虑干扰路径 DOA 的有界误差，联合设计天线位置与逐频点接收合并器，以最大化所有采样频点与允许路径 DOA 组合下的最坏情况输出 SINR。本文的主要贡献如下：

- **问题建模：** 针对具有多条相干传播路径的单干扰源场景，构建了鲁棒宽带 MA 接收优化问题。在每个频点，干扰信道同时保留了路径时延引起的相位差以及依赖于 DOA 和天线位置的空间相位。在期望信道单位增益约束和各频点期望信号功率相同的条件下，最大化最坏情况输出 SINR 等价于最小化最坏情况输出干扰加噪声功率。对于给定的阵列构型，鲁棒合并问题可在各频点间独立求解，其最优值的最大值决定了该构型的全频带代价。
- **CAFO 算法设计：** 提出了一种基于逐频点原对偶界的天线位置优化算法（CAFO）。随着天线移动，决定全频带代价的瓶颈频点可能发生迁移，因此在每次试验构型评估时对所有频点高精度求解鲁棒合并问题代价高昂。针对有限的 DOA 设计场景集，我们在每个频点利用可行合并器构造上界、利用对偶可行解构造下界。若某频点的上界低于另一频点的下界，则前者不可能决定当前构型的全频带代价。CAFO 利用该条件筛选需要精确内层求解的频点。此外，我们通过比较试验构型的全频带上界与当前构型的全频带下界，推导了接受位置更新的充分条件：只要该条件成立，即使内层合并问题未精确求解，也能保证更新严格降低全频带代价。
- **性能与效率验证：** 我们通过大量仿真评估了所提可移动天线辅助宽带鲁棒接收方案。结果表明，与固定阵列相比，优化阵元位置能够改善带内最坏接收性能。在代表性带宽设定下，依据全带响应优化阵元位置比仅依据中心频点优化位置的方案将平均最坏输出 SINR 提高了约 3.7 dB。当干扰到达角存在估计误差时，显式考虑角度不确定性能够减轻仅依据标称角度设计所导致的性能下降。此外，与全频点 SQP 相比，CAFO 将设计时间的中位数缩短了约 64.5%，两种方法的最坏输出 SINR 中位数仅相差 0.04 dB。这些结果表明，所提方案能够在干扰到达角不确定的宽带环境中提高接收可靠性，同时减少接收设计所需的计算量与时间。

> [!note] 符号说明
> 粗体小写与大写字母分别表示向量和矩阵；上标 $(\cdot)^{\mathsf{T}}$ 和 $(\cdot)^{\mathrm{H}}$ 分别表示转置和共轭转置；$\|\cdot\|_2$、$\mathbb{R}$ 和 $\mathbb{C}$ 分别表示欧几里得范数、实数集和复数集。

---

## 2. 系统模型

本节介绍所考虑的宽带 MA 辅助抗干扰接收系统（如图 1 所示），随后给出频率选择性多径信道模型、干扰 DOA 不确定性模型以及最坏情况接收性能指标。

### 2.1 可移动天线宽带接收机

本文考虑如图 1 所示的 MA 赋能宽带抗干扰接收系统，包含一个期望发射机、一个干扰机以及一个配备 $M$ 根 MA 的接收机。期望发射机发送单路数据流，干扰机发射干扰信号；两路信号均经历多径传播到达接收机（周围建筑物与车辆作为典型散射体）。

由于干扰机与接收机是非合作的，接收机无法直接获取干扰机的精确方向信息。虽然可以通过接收观测估计干扰路径的 DOA，但估计误差会导致其偏离真实方向。因此，假设每条干扰路径的 DOA 位于其估计值附近的有界不确定区域内。

为抑制干扰，接收端 MA 可在二维区域内独立重新定位。接收机采用全数字架构：一旦 MA 几何构型确定，在所考虑的接收间隔内保持固定，并在整个工作频带内共享；数字合并则按频点独立进行。

> *图 1：干扰 DOA 不确定性下宽带 MA 辅助抗干扰系统模型（`0.pdf`）。*

令 $\mathbf{p}_m = [x_m, y_m]^{\mathsf{T}} \in \mathbb{R}^2$ 表示第 $m$ 根 MA 的位置，$\mathbf{P} = [\mathbf{p}_1, \ldots, \mathbf{p}_M]^{\mathsf{T}} \in \mathbb{R}^{M \times 2}$ 汇集所有天线坐标。可行位置集合为
$$
\mathcal{P} = \big\{ \mathbf{P} : \mathbf{p}_m \in \mathcal{R}, \ \forall m, \quad \|\mathbf{p}_m - \mathbf{p}_n\|_2 \ge d_{\min}, \ \forall m < n \big\}, \tag{1}
$$
其中 $\mathcal{R} = [-A/2, A/2] \times [-A/2, A/2]$ 是边长为 $A$ 的正方形移动区域，$d_{\min}$ 为最小阵元间距。

令 $f_c$ 和 $B$ 分别表示中心频率和工作带宽，宽带信道定义在连续频率区间 $[f_c - B/2, f_c + B/2]$ 上。为进行数值评估，考虑 $K$ 个均匀间隔的采样频点：
$$
f_k = f_c - \frac{B}{2} + \frac{(k-1)B}{K-1}, \quad k = 1, \ldots, K. \tag{2}
$$

在远场平面波模型下，导向矢量为
$$
\mathbf{a}(f, \theta; \mathbf{P}) = \left[ \exp\left( \mathrm{j} \frac{2\pi f}{c} \mathbf{p}_m^{\mathsf{T}} \mathbf{u}(\theta) \right) \right]_{m=1}^{M}, \tag{3}
$$
其中 $c$ 为传播速度，$\mathbf{u}(\theta) = [\cos\theta, \sin\theta]^{\mathsf{T}}$。本文考虑方位角 DOA 不确定性，假设俯仰角固定。

### 2.2 频率选择性多径信道

期望信号与干扰均经历相干多径传播。对 $q \in \{s, j\}$，令 $L_q$ 表示路径数，$\alpha_{q,\ell}$、$\tau_{q,\ell}$ 和 $\theta_{q,\ell}$ 分别表示第 $\ell$ 条路径的复增益、传播时延和方位角。在频点 $f_k$ 处，对应的信道向量为
$$
\mathbf{h}_{q,k}(\mathbf{P}) = \sum_{\ell=1}^{L_q} \alpha_{q,\ell} \exp\left[ -\mathrm{j} 2\pi (f_k - f_c) \tau_{q,\ell} \right] \mathbf{a}(f_k, \theta_{q,\ell}; \mathbf{P}). \tag{4}
$$
各路径传播时延在中心频率处引起的相位已吸收进 $\alpha_{q,\ell}$ 中。

假设期望信号的 CSI 已知，而干扰多径分量的 DOA 存在估计误差。具体而言，第 $\ell$ 条干扰路径的实际 DOA 建模为
$$
\theta_{j,\ell} = \widehat{\theta}_{j,\ell} + \delta_\ell, \qquad |\delta_\ell| \le \Delta, \quad \ell = 1, \ldots, L_j, \tag{5}
$$
其中 $\widehat{\theta}_{j,\ell}$ 和 $\delta_\ell$ 分别表示名义 DOA 及其估计误差。其余干扰信道参数假设已知，以独立分析 DOA 估计误差的影响。定义联合 DOA 误差向量 $\boldsymbol{\delta} = [\delta_1, \ldots, \delta_{L_j}]^{\mathsf{T}}$，不确定性集合为
$$
\mathcal{U}(\Delta) = \left\{ \boldsymbol{\delta} \in \mathbb{R}^{L_j} : |\delta_\ell| \le \Delta, \ \forall \ell \right\}. \tag{6}
$$
每条干扰路径的 DOA 误差在所有采样频点上共享。

### 2.3 接收信号与最坏情况 SINR

在第 $k$ 个采样频点，接收信号向量建模为
$$
\mathbf{y}_k = \sqrt{P_s}\,\mathbf{h}_{s,k}(\mathbf{P}) s_k + \sqrt{P_j}\,\mathbf{h}_{j,k}(\mathbf{P}, \boldsymbol{\delta}) j_k + \mathbf{n}_k. \tag{7}
$$
其中 $P_s$ 和 $P_j$ 分别为期望信号与干扰功率，源信号 $s_k$ 和 $j_k$ 互不相关且具有单位功率，加性噪声服从 $\mathbf{n}_k \sim \mathcal{CN}(\mathbf{0}, \sigma^2 \mathbf{I}_M)$。

令 $\mathbf{w}_k \in \mathbb{C}^M$ 为频点 $f_k$ 处的接收合并向量，输出 $z_k = \mathbf{w}_k^{\mathrm{H}} \mathbf{y}_k$ 的 SINR 为
$$
\gamma_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}) = \frac{P_s \big| \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) \big|^2}{P_j \big| \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{j,k}(\mathbf{P}, \boldsymbol{\delta}) \big|^2 + \sigma^2 \|\mathbf{w}_k\|_2^2}. \tag{8}
$$
施加无失真响应归一化约束
$$
\mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1, \quad k = 1, \ldots, K, \tag{9}
$$
使期望信号输出功率固定为 $P_s$。采样频带上的最坏情况 SINR 定义为
$$
\gamma_{\mathrm{wc}}\big(\mathbf{P}, \{\mathbf{w}_k\}\big) = \min_{\substack{1 \le k \le K \\ \boldsymbol{\delta} \in \mathcal{U}(\Delta)}} \gamma_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}). \tag{10}
$$

下一节将建立公共 MA 几何构型 $\mathbf{P}$ 与频点相关合并向量 $\{\mathbf{w}_k\}_{k=1}^{K}$ 的联合优化问题。

---

## 3. 鲁棒宽带 MA 设计

### 3.1 问题建模与挑战

基于第 2 节的系统模型，我们联合优化公共 MA 位置与逐频点接收合并向量，以最大化工作频带和有界干扰 DOA 不确定集上的最坏情况 SINR：
$$
\begin{aligned}
\max_{\mathbf{P}, \{\mathbf{w}_k\}} \quad & \min_{\substack{1 \le k \le K \\ \boldsymbol{\delta} \in \mathcal{U}(\Delta)}} \gamma_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}) \\
\mathrm{s.t.} \quad & \mathbf{P} \in \mathcal{P}, \\
& \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1, \quad \forall k.
\end{aligned} \tag{11}
$$
所有采样频点共享同一 MA 构型 $\mathbf{P}$，而各频点采用独立设计的合并向量 $\mathbf{w}_k$。

在无失真响应约束下，期望信号输出功率恒为 $P_s$。定义干扰加噪声协方差矩阵及对应输出功率为
$$
\begin{aligned}
\mathbf{R}_k(\mathbf{P}, \boldsymbol{\delta}) &= P_j \mathbf{h}_{j,k}(\mathbf{P}, \boldsymbol{\delta}) \mathbf{h}_{j,k}^{\mathrm{H}}(\mathbf{P}, \boldsymbol{\delta}) + \sigma^2 \mathbf{I}, \\
J_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}) &= \mathbf{w}_k^{\mathrm{H}} \mathbf{R}_k(\mathbf{P}, \boldsymbol{\delta}) \mathbf{w}_k.
\end{aligned} \tag{12}
$$
由此 SINR 可表示为 $\gamma_k = P_s / J_k$。由于 $P_s$ 为常数且 $J_k > 0$，最大化最坏情况 SINR 等价于最小化最大干扰加噪声输出功率，问题 (11) 等价改写为
$$
\begin{aligned}
\min_{\mathbf{P}, \{\mathbf{w}_k\}} \quad & \max_{\substack{1 \le k \le K \\ \boldsymbol{\delta} \in \mathcal{U}(\Delta)}} J_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}) \\
\mathrm{s.t.} \quad & \mathbf{P} \in \mathcal{P}, \\
& \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1, \quad \forall k.
\end{aligned} \tag{13}
$$

尽管完成了等价转换，该问题仍面临多重挑战：第一，连续联合 DOA 不确定性要求进行最坏情况干扰评估；第二，公共 MA 构型同时影响随频率变化的期望与干扰信道，导致全频带内存在相互竞争的位置灵敏度；第三，最小阵元间距约束引入了非凸性，且最坏情况频点与 DOA 实现的切换会导致目标函数非光滑。此外，每次 MA 位置更新通常需要对所有采样频点反复求解鲁棒合并优化，在迭代位置优化过程中带来巨大的计算开销。这促使我们进行结构化重构，以利用频点可分性与鲁棒合并的对偶结构。

### 3.2 问题结构化重构

为使连续 DOA 不确定性可处理，引入有限的联合 DOA 误差场景集 $\mathcal{D} = \{\boldsymbol{\delta}^{(i)}\}_{i=1}^{N_d} \subset \mathcal{U}(\Delta)$。每个场景指定所有干扰路径的 DOA 误差并在各频点间共享。定义 $\mathbf{R}_{k,i}(\mathbf{P}) = \mathbf{R}_k(\mathbf{P}, \boldsymbol{\delta}^{(i)})$ 和 $J_{k,i}(\mathbf{P}, \mathbf{w}_k) = \mathbf{w}_k^{\mathrm{H}} \mathbf{R}_{k,i}(\mathbf{P}) \mathbf{w}_k$，得到 (13) 的有限场景近似：
$$
\begin{aligned}
\min_{\mathbf{P}, \{\mathbf{w}_k\}} \quad & \max_{\substack{1 \le k \le K \\ 1 \le i \le N_d}} J_{k,i}(\mathbf{P}, \mathbf{w}_k) \\
\mathrm{s.t.} \quad & \mathbf{P} \in \mathcal{P}, \\
& \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1, \quad \forall k.
\end{aligned} \tag{14}
$$
场景离散化是对连续不确定集的近似；后续所有重构对于该有限场景问题均为精确等价。

尽管各频点共享同一 MA 位置，但在固定 $\mathbf{P}$ 时，各频点的合并约束相互独立。令 $\mathcal{W}_k(\mathbf{P}) = \{ \mathbf{w}_k : \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1 \}$，定义频点 $f_k$ 处的最优鲁棒输出功率为
$$
v_k(\mathbf{P}) = \min_{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})} \max_{1 \le i \le N_d} J_{k,i}(\mathbf{P}, \mathbf{w}_k). \tag{15}
$$
由合并变量跨频点的独立性可得
$$
\min_{\{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})\}} \max_{k,i} J_{k,i}(\mathbf{P}, \mathbf{w}_k) = \max_{1 \le k \le K} v_k(\mathbf{P}). \tag{16}
$$
证明见附录 A。因此，对任意固定 MA 构型，合并向量可在各频点间独立优化。

对于固定 $\mathbf{P}$，单频点问题 $v_k(\mathbf{P})$ 可写成凸上镜图（epigraph）形式：
$$
\begin{aligned}
\min_{\mathbf{w}_k, t_k} \quad & t_k \\
\mathrm{s.t.} \quad & \mathbf{w}_k^{\mathrm{H}} \mathbf{R}_{k,i}(\mathbf{P}) \mathbf{w}_k \le t_k, \quad \forall i, \\
& \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1.
\end{aligned} \tag{17}
$$
由于 $\mathbf{R}_{k,i}(\mathbf{P}) \succ \mathbf{0}$，且当 $\mathbf{h}_{s,k}(\mathbf{P}) \neq \mathbf{0}$ 时 Slater 条件成立，强对偶性成立。

引入场景乘子 $\mathbf{q}_k$，定义
$$
\begin{aligned}
\mathcal{Q} &= \left\{ \mathbf{q}_k \in \mathbb{R}_+^{N_d} : \sum_{i=1}^{N_d} q_{k,i} = 1 \right\}, \\
\mathbf{R}_k(\mathbf{P}, \mathbf{q}_k) &= \sum_{i=1}^{N_d} q_{k,i} \mathbf{R}_{k,i}(\mathbf{P}).
\end{aligned} \tag{18}
$$
对任意 $\mathbf{q}_k \in \mathcal{Q}$，对应的加权合并问题具有 MVDR 闭式解
$$
\mathbf{w}_k(\mathbf{P}, \mathbf{q}_k) = \frac{\mathbf{R}_k^{-1} \mathbf{h}_{s,k}}{\mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k}}, \tag{19}
$$
其最优值为
$$
\phi_k(\mathbf{P}, \mathbf{q}_k) = \frac{1}{\mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k}}. \tag{20}
$$
由强对偶性可得
$$
v_k(\mathbf{P}) = \max_{\mathbf{q}_k \in \mathcal{Q}} \phi_k(\mathbf{P}, \mathbf{q}_k). \tag{21}
$$
将最优对偶解 $\mathbf{q}_k^\star$ 代入 (19) 即可恢复最优合并向量（含 KKT 条件的详细证明见附录 B）。

结合频点分解与强对偶重构，有限场景问题归结为仅关于位置的优化问题：
$$
\min_{\mathbf{P} \in \mathcal{P}} \ V(\mathbf{P}), \qquad V(\mathbf{P}) = \max_{1 \le k \le K} \max_{\mathbf{q}_k \in \mathcal{Q}} \phi_k(\mathbf{P}, \mathbf{q}_k). \tag{22}
$$
该重构消除了显式合并变量，同时保留了每个固定构型下的最优鲁棒响应。然而，由于几何约束以及最坏情况频点与对偶解的切换，位置优化仍是非凸且可能非光滑的，且全频点反复求解鲁棒合并子问题开销巨大。为此，我们利用强对偶结构推导可计算的上下界，并据此设计认证活跃频点优化（CAFO）算法。

### 3.3 认证活跃频点优化（CAFO）算法

宽带 MA 接收的核心难点在于共享天线构型与最坏频点性能准则：位置更新会影响所有频点的鲁棒接收性能，并可能导致全频带瓶颈发生迁移。传统全频点 SQP 在线搜索的每次试验构型评估中均对所有频点求解鲁棒合并问题，计算冗余极大；此外，内层数值求解的误差还会影响外层 Armijo 线搜索准则——附录 C 的分析表明，当试验构型的内层误差大于当前构型时，数值 Armijo 条件会变得过于严苛，可能保守地拒绝原本满足精确充分下降条件的试验步。

为此，CAFO 引入了两种互补机制：
1. **高效频点筛选：** 利用原对偶界排除非瓶颈频点，并在位置变化后动态更新潜在瓶颈集合，减少不必要的内层求解。
2. **可靠位置更新：** 利用可行接收合并器与原对偶认证评估试验步的接受性，避免非精确内层解导致的保守拒绝。

#### 3.3.1 高效频点筛选

令 $\mathbf{x} = \operatorname{vec}(\mathbf{P}) / \lambda_c \in \mathbb{R}^{2M}$，其中 $\lambda_c = c / f_c$。对每个频点，给定对偶可行向量 $\bar{\mathbf{q}}_k \in \mathcal{Q}$ 和无失真合并器 $\bar{\mathbf{w}}_k \in \mathcal{W}_k(\mathbf{x})$，定义
$$
\begin{aligned}
L_k(\mathbf{x}) &\triangleq \phi_k(\mathbf{x}, \bar{\mathbf{q}}_k) \le v_k(\mathbf{x}), \\
U_k(\mathbf{x}) &\triangleq \max_{1 \le i \le N_d} \bar{\mathbf{w}}_k^{\mathrm{H}} \mathbf{R}_{k,i}(\mathbf{x}) \bar{\mathbf{w}}_k \ge v_k(\mathbf{x}).
\end{aligned} \tag{23}
$$
由于 $\mathcal{Q}$ 与几何构型无关，缓存的对偶向量在位置更新后仍保持可行；缓存的合并器经归一化即可满足新的无失真约束。因此，无需重新求解所有内层问题即可更新上下界。

设 $L(\mathbf{x}) = \max_k L_k(\mathbf{x})$，$U(\mathbf{x}) = \max_k U_k(\mathbf{x})$。由于 $L(\mathbf{x}) \le V(\mathbf{x}) \le U(\mathbf{x})$，有
$$
U_k(\mathbf{x}) < L(\mathbf{x}) \quad \Longrightarrow \quad k \notin \arg\max_j v_j(\mathbf{x}). \tag{24}
$$
根据命题 1（证明见附录 C），满足 (24) 的频点可安全地从当前最坏频点集合中排除。我们维护工作频点集合：
$$
\mathcal{A}_t = \left\{ k : U_k(\mathbf{x}^{(t)}) \ge L(\mathbf{x}^{(t)}) - \epsilon_t \right\}, \quad \epsilon_t \ge 0. \tag{25}
$$
该集合包含所有当前最坏频点并保留近瓶颈候选频点，仅在需要更紧的界或位置梯度时进行选择性内层精化。

#### 3.3.2 可靠位置更新

令 $\mathbf{x}_m$ 表示第 $m$ 根天线的归一化位置（坐标 $x_{m,d} = p_{m,d}/\lambda_c$）。对固定对偶可行向量 $\mathbf{q}_k$，当 $\mathbf{h}_{s,k}(\mathbf{x}) \neq \mathbf{0}$ 时，$\phi_k(\mathbf{x}, \mathbf{q}_k)$ 对坐标 $x_r$ 的导数为
$$
\frac{\partial \phi_k}{\partial x_r} = \mathbf{w}_k^{\mathrm{H}} \frac{\partial \mathbf{R}_k}{\partial x_r} \mathbf{w}_k - 2 \phi_k \operatorname{Re}\left\{ \mathbf{w}_k^{\mathrm{H}} \frac{\partial \mathbf{h}_{s,k}}{\partial x_r} \right\}, \tag{26}
$$
其中 $\mathbf{w}_k$ 为同一 $\mathbf{q}_k$ 对应的 MVDR 解 (19)。导向矢量导数为
$$
\frac{\partial a_m(f_k, \theta; \mathbf{x})}{\partial x_{m,d}} = \mathrm{j} 2\pi \frac{f_k}{f_c} u_d(\theta) a_m(f_k, \theta; \mathbf{x}), \tag{27}
$$
信道与协方差导数可由链式法则直接求得。

在当前已接受位置 $\mathbf{x}^{(t)}$，令 $\widehat{\mathbf{q}}_{k,t}$ 为 $k \in \mathcal{A}_t$ 的精化对偶可行向量，定义 $\ell_{k,t} = \phi_k(\mathbf{x}^{(t)}, \widehat{\mathbf{q}}_{k,t})$ 和 $\mathbf{g}_{k,t} = \nabla_{\mathbf{x}} \phi_k(\mathbf{x}^{(t)}, \widehat{\mathbf{q}}_{k,t})$。搜索方向 $\mathbf{d}_t$ 通过求解以下二次规划（QP）获得：
$$
\begin{aligned}
\min_{\mathbf{d}, \eta} \quad & \eta + \frac{\mu_t}{2} \|\mathbf{d}\|_2^2 \\
\mathrm{s.t.} \quad & \ell_{k,t} + \mathbf{g}_{k,t}^{\mathsf{T}} \mathbf{d} \le \eta, \quad k \in \mathcal{A}_t, \\
& \mathbf{x}^{(t)} + \mathbf{d} \in \mathcal{X}_{\mathrm{box}}, \\
& \|\mathbf{d}\|_\infty \le \rho_t, \\
& 2 (\mathbf{r}_{mn}^{(t)})^{\mathsf{T}} (\mathbf{d}_m - \mathbf{d}_n) \ge \bar{d}_{\min}^2 - \|\mathbf{r}_{mn}^{(t)}\|_2^2, \quad m < n,
\end{aligned} \tag{28}
$$
其中 $\mathbf{r}_{mn}^{(t)} = \mathbf{x}_m^{(t)} - \mathbf{x}_n^{(t)}$，$\bar{d}_{\min} = d_{\min}/\lambda_c$，$\mathcal{X}_{\mathrm{box}} = [-A/(2\lambda_c), A/(2\lambda_c)]^{2M}$。线性化间距约束构成了可行域的内近似，因此对 $0 \le \alpha \le 1$，缩放步长 $\alpha \mathbf{d}_t$ 始终保持可行性。

定义局部模型 $m_t(\mathbf{d}) = \max_{k \in \mathcal{A}_t} \{\ell_{k,t} + \mathbf{g}_{k,t}^{\mathsf{T}} \mathbf{d}\}$ 及预测下降量 $\Delta_t = m_t(\mathbf{0}) - m_t(\mathbf{d}_t)$。当 $\Delta_t > 0$ 时，CAFO 评估试验位置 $\mathbf{x}^{+} = \mathbf{x}^{(t)} + \alpha \mathbf{d}_t$ 并在全部 $K$ 个频点上计算上下界。令 $L_t = L(\mathbf{x}^{(t)})$，$U_+ = U(\mathbf{x}^{+})$，$L_+ = L(\mathbf{x}^{+})$，认证充分下降准则为
$$
U_+ \le T_t(\alpha), \qquad T_t(\alpha) = L_t - c_a \alpha \Delta_t, \qquad 0 < c_a < 1. \tag{29}
$$
记 $V_t = V(\mathbf{x}^{(t)})$，$V_+ = V(\mathbf{x}^{+})$，该准则等价于
$$
V_t - V_+ \ge c_a \alpha \Delta_t + \underbrace{(V_t - L_t)}_{\text{当前下界间隙}} + \underbrace{(U_+ - V_+)}_{\text{试验上界间隙}}. \tag{30}
$$
两个间隙均非负，因此任何被接受的步长都保证真实目标至少下降 $c_a \alpha \Delta_t$。若 $L_+ > T_t(\alpha)$，试验步直接失败；若 $L_+ \le T_t(\alpha) < U_+$，CAFO 仅对导致测试未决的频点（$U_{k,+} > T_t(\alpha)$）进行精化。一旦接受，即保留产生 $U_+$ 的可行合并器作为下一迭代的原缓存。完整流程见算法 1。

> [!info] 算法 1：认证活跃频点优化（CAFO）
> **输入：** 可行初始构型集、设计场景集 $\mathcal{D}$、容差与信赖域参数。
> **输出：** 选定构型 $\mathbf{x}^{\star}$ 与可行合并器 $\{\mathbf{w}_k^{\star}\}_{k=1}^{K}$。
>
> 1. $U_{\mathrm{best}} \gets +\infty$。
> 2. **对**每个初始构型 $\mathbf{x}^{(0)}$：
>    1. 初始化信赖域与原对偶缓存。
>    2. **对** $t = 0, \ldots, T-1$：
>       3. 在 $\mathbf{x}^{(t)}$ 更新所有频点上下界，并按 (25) 构建 $\mathcal{A}_t$。
>       4. 对 $k \in \mathcal{A}_t$ 精化内层解并构建局部一阶模型。
>       5. $L_t \gets \max_k L_k(\mathbf{x}^{(t)})$。
>       6. 求解 QP (28) 得搜索方向 $\mathbf{d}_t$。
>       7. 置 $\mathrm{accepted} \gets \mathrm{false}$，$\alpha \gets 0$。
>       8. **若** QP 求解成功：计算 $\Delta_t \gets m_t(\mathbf{0}) - m_t(\mathbf{d}_t)$；若 $\Delta_t > 0$ 则 $\alpha \gets 1$。
>       9. **当** $\alpha > 0$ 且 $\alpha \ge \alpha_{\min}$：
>          - $\mathbf{x}^{+} \gets \mathbf{x}^{(t)} + \alpha \mathbf{d}_t$；若 $\mathbf{x}^{+}$ 不可行则 $\alpha$ 减半并继续。
>          - 计算所有频点的 $L_{k,+}$、$U_{k,+}$ 并缓存可行试验合并器。
>          - $L_+ \gets \max_k L_{k,+}$，$U_+ \gets \max_k U_{k,+}$，$T_t(\alpha) \gets L_t - c_a \alpha \Delta_t$。
>          - 当 $L_+ \le T_t(\alpha) < U_+$ 且仍有预算时，精化满足 $U_{k,+} > T_t(\alpha)$ 的频点并更新上下界与缓存。
>          - **若** $U_+ \le T_t(\alpha)$：接受 $\mathbf{x}^{(t+1)} \gets \mathbf{x}^{+}$ 及试验缓存，置 $\mathrm{accepted} \gets \mathrm{true}$ 并跳出循环。
>          - $\alpha \gets \alpha / 2$。
>       10. **若** $\mathrm{accepted} = \mathrm{false}$：保持 $\mathbf{x}^{(t+1)} = \mathbf{x}^{(t)}$ 及缓存，并缩小信赖域。
>    11. 评估最终合并器组在所有频点与 $\mathcal{D}$ 上的最坏情况输出功率 $U_{\mathrm{end}}$。
>    12. **若** $U_{\mathrm{end}} < U_{\mathrm{best}}$：更新 $U_{\mathrm{best}} \gets U_{\mathrm{end}}$，保存 $\mathbf{x}^{(T)}$ 及其合并器作为 $\mathbf{x}^{\star}$ 和 $\{\mathbf{w}_k^\star\}$。

---

## 4. 数值仿真结果

### 4.1 仿真设置

考虑单用户上行链路，接收端配备 $M = 4$ 根 MA，可在边长 $A = 0.28\text{ m}$（$A/\lambda_c \approx 1.54$，中心频率 $f_c = 1.65\text{ GHz}$）的正方形区域内移动，最小阵元间距 $d_{\min} = \lambda_c / 2$。在工作带宽 $B > 0$ 内取 $K = 64$ 个均匀采样频点（含带边）。期望信号与干扰信号各包含 3 条相干路径，干扰路径时延跨度为 $50\text{ ns}$，DOA 估计误差半宽 $\Delta = 5^\circ$。设 $P_s = 1$，$\sigma^2 = 0.4$；带宽扫描与消融实验取 $P_j = 100$（对应源干信比 $\text{J/S} = 20\text{ dB}$）。

带宽扫描与消融实验均基于 $100$ 次信道实现（名义路径角与时延固定，非主径相位独立随机抽取）。鲁棒设计采用 $48$ 个联合 DOA 误差场景，并在包含独立随机角偏移及所有联合角顶点的独立审计集上进行评估。先取各次实现中所有采样频点与审计场景的最小输出 SINR，再对 dB 值取平均得到平均联合最坏情况 SINR；经验接收成功率定义为联合最坏情况 SINR 不低于 $0\text{ dB}$ 的实现比例。

### 4.2 全频带天线位置优化的效果

> *图 2：宽带接收性能（`Figures/fig_4_fullband_sinr_and_bandwidth.pdf`）。(a) 典型信道实现下 $300\text{ MHz}$ 频带内逐频点最坏情况 SINR；(b) 固定干扰时延跨度 $50\text{ ns}$ 时平均联合最坏情况 SINR 随工作带宽的变化。*

图 2(a) 展示了 64 个频点上经审计集评估的最坏情况 SINR。尽管 Center-MA-Robust 在 $1.615\text{ GHz}$ 处达到近 $8\text{ dB}$，但在 $1.529\text{ GHz}$ 处骤降至约 $-0.5\text{ dB}$。相比之下，Full-Frequency Robust MA 与 CAFO 的最小 SINR 分别约为 $2.0\text{ dB}$ 和 $1.9\text{ dB}$，较 Center-MA-Robust 提升约 $2.5\text{ dB}$ 和 $2.4\text{ dB}$。此外，Center-MA-Robust 的最坏频点位于带内而非中心或边缘，说明仅评估少数预定义频点存在明显局限。

图 2(b) 展示了平均联合最坏情况 SINR 随带宽的变化。当 $B = 40\text{ MHz}$ 时，Full-Frequency Robust MA 达到约 $2.6\text{ dB}$，而 Center-MA-Robust 仅为 $-1.1\text{ dB}$；当带宽增至 $300\text{ MHz}$ 时，两者分别降至约 $2.0\text{ dB}$ 和 $-2.0\text{ dB}$，性能差距从 $3.7\text{ dB}$ 扩大到 $4.0\text{ dB}$。这是因为更大带宽加剧了不同时延干扰路径间的相对相位变化。CAFO 在所有测试带宽下均紧贴 Full-Frequency Robust MA，验证了频点筛选的有效性。

### 4.3 干扰功率的影响

> *图 3：源干信比（J/S）对 (a) 平均联合最坏情况 SINR 和 (b) $0\text{ dB}$ 门限下经验接收成功率的影响（`Figures/fig_5_jsr_sweep.pdf`）。*

图 3(a) 显示，随 J/S 增大，所有方案的 SINR 均下降，而 CAFO 始终接近 Full-Frequency Robust MA。在 $\text{J/S} = 15\text{ dB}$ 时，CAFO 与 Center-MA-Robust 分别达到约 $3.4\text{ dB}$ 和 $1.4\text{ dB}$；在 $20\text{ dB}$ 时，两者分别降至约 $1.4\text{ dB}$ 和 $-1.8\text{ dB}$（Full-Frequency Robust MA 约为 $1.8\text{ dB}$），CAFO 较 Center-MA-Robust 仍保持 $3.2\text{ dB}$ 增益。

图 3(b) 显示，在 $15\text{ dB}$ 时，Center-MA-Robust、Full-Frequency Robust MA 与 CAFO 均实现 $100\%$ 成功率；在 $20\text{ dB}$ 时，两种全频带方案仍保持 $100\%$ 成功率，而其余四种方案在所有实现中均未达到 $0\text{ dB}$ 门限；当 J/S 增至 $25\text{ dB}$ 时，两种全频带方案的平均最坏情况 SINR 降至约 $-2.4\text{ dB}$，成功率降为零。总体而言，全频带方案可支持的满成功率干信比上限比 Center-MA-Robust 高出 $5\text{ dB}$。

### 4.4 消融实验与计算开销

> *图 4：(a) 经审计的联合最坏情况 SINR 与 (b) 单次信道实现设计时间的经验累积分布函数（CDF）（`Figures/fig_6_cafo_ablation_cdf.pdf`）。All-Frequency-SQP 为 Full-Frequency Robust MA 基准所用的求解器。*

图 4(a) 对比了四种方法的联合最坏情况 SINR 分布。All-Frequency-SQP 与 CAFO 的中位 SINR 分别约为 $2.03\text{ dB}$ 和 $1.99\text{ dB}$，两者在全部测试实现中均满足 $0\text{ dB}$ 接收门限。

图 4(b) 展示了两种加速机制的计算开销节省：仅启用频点筛选可将中位设计时间从 $8.3\text{ s}$ 降至 $4.9\text{ s}$；仅启用基于界的认证位置更新可降至 $4.2\text{ s}$；CAFO 结合两种机制进一步降至 $2.9\text{ s}$。相比 All-Frequency-SQP，CAFO 将中位设计时间缩短约 $65\%$，而中位联合最坏情况 SINR 仅损失 $0.04\text{ dB}$。

---

## 5. 结论

本文研究了干扰路径 DOA 存在有界估计误差时的 MA 辅助宽带抗干扰接收问题。基于同时考虑路径时延与空间相位的宽带多径信道模型，我们提出了全频带共享天线位置与逐频点接收合并权值的联合鲁棒设计方法。仿真表明，在鲁棒合并下，MA 位置优化较固定阵列显著提升了平均最坏情况输出 SINR；显式建模 DOA 不确定性有效缓解了仅依赖名义 DOA 时的性能退化；全频带位置优化进一步优于中心频点位置优化。所提出的 CAFO 算法在保持与全频点 SQP 相近最坏情况输出 SINR 的同时，显著减少了高精度内层求解次数与设计时间。未来工作可将本框架拓展至卫星链路与多用户上行场景，研究多干扰源及期望信号 DOA 分布不确定性下的联合天线定位与接收合并。

---

## 附录

### 附录 A：频点分解的证明

对任意固定可行 MA 构型 $\mathbf{P}$，定义 $G_k(\mathbf{w}_k; \mathbf{P}) = \max_{1 \le i \le N_d} J_{k,i}(\mathbf{P}, \mathbf{w}_k)$，由 (15) 有 $v_k(\mathbf{P}) = \min_{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})} G_k(\mathbf{w}_k; \mathbf{P})$。对任意可行集合 $\{\mathbf{w}_k\}_{k=1}^K$，均有 $G_k(\mathbf{w}_k; \mathbf{P}) \ge v_k(\mathbf{P})$，从而
$$
\min_{\{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})\}} \max_k G_k(\mathbf{w}_k; \mathbf{P}) \ge \max_k v_k(\mathbf{P}). \tag{A.1}
$$
另一方面，取各频点最优解 $\mathbf{w}_k^\star \in \arg\min_{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})} G_k(\mathbf{w}_k; \mathbf{P})$（因 $\mathbf{h}_{s,k}(\mathbf{P}) \neq \mathbf{0}$ 且噪声协方差正定，最优解存在）。由于合并约束跨频点独立，联合可行域满足 $\mathcal{W}(\mathbf{P}) = \prod_{k=1}^K \mathcal{W}_k(\mathbf{P})$，故 $\{\mathbf{w}_k^\star\}_{k=1}^K$ 联合可行，从而
$$
\min_{\{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})\}} \max_k G_k(\mathbf{w}_k; \mathbf{P}) \le \max_k G_k(\mathbf{w}_k^\star; \mathbf{P}) = \max_k v_k(\mathbf{P}). \tag{A.2}
$$
结合 (A.1) 与 (A.2) 即得 (16)。$\blacksquare$

### 附录 B：强对偶性与 KKT 条件证明

对固定 $\mathbf{P}$ 和频点 $f_k$，由于 $\mathbf{R}_{k,i}(\mathbf{P}) \succ \mathbf{0}$，问题 (17) 为凸优化问题；且当 $\mathbf{h}_{s,k}(\mathbf{P}) \neq \mathbf{0}$ 时，取 $\mathbf{w}_{k,0} = \mathbf{h}_{s,k}(\mathbf{P}) / \|\mathbf{h}_{s,k}(\mathbf{P})\|_2^2$ 与 $t_{k,0} > \max_i J_{k,i}(\mathbf{P}, \mathbf{w}_{k,0})$ 构成严格可行点，故 Slater 条件成立。

引入非负乘子 $q_{k,i} \ge 0$，保留无失真约束在可行域内，拉格朗日函数为
$$
\mathcal{L}_k(\mathbf{w}_k, t_k, \mathbf{q}_k) = \left(1 - \sum_{i=1}^{N_d} q_{k,i}\right) t_k + \mathbf{w}_k^{\mathrm{H}} \left(\sum_{i=1}^{N_d} q_{k,i} \mathbf{R}_{k,i}\right) \mathbf{w}_k. \tag{B.1}
$$
对 $t_k \in \mathbb{R}$ 最小化要求 $\sum_i q_{k,i} = 1$，结合 $q_{k,i} \ge 0$ 得单纯形 $\mathcal{Q}$。对任意 $\mathbf{q}_k \in \mathcal{Q}$，由 Cauchy–Schwarz 不等式
$$
1 = \left| \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k} \right|^2 \le \left( \mathbf{w}_k^{\mathrm{H}} \mathbf{R}_k \mathbf{w}_k \right) \left( \mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k} \right), \tag{B.2}
$$
等号在 $\mathbf{w}_k(\mathbf{P}, \mathbf{q}_k) = \frac{\mathbf{R}_k^{-1} \mathbf{h}_{s,k}}{\mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k}}$ 处取得，故 $\phi_k(\mathbf{P}, \mathbf{q}_k) = \frac{1}{\mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k}}$。由凸性与 Slater 条件，强对偶性成立，即 $v_k(\mathbf{P}) = \max_{\mathbf{q}_k \in \mathcal{Q}} \phi_k(\mathbf{P}, \mathbf{q}_k)$。

设 $\mathbf{q}_k^\star$ 与 $\mathbf{w}_k^{\mathrm{p}}$ 分别为对偶与原最优解，由强对偶链式不等式可知各不等号均取等，结合 $\mathbf{R}_k(\mathbf{P}, \mathbf{q}_k^\star) \succ \mathbf{0}$ 的唯一极小值性，得 $\mathbf{w}_k^{\mathrm{p}} = \mathbf{w}_k(\mathbf{P}, \mathbf{q}_k^\star) \triangleq \mathbf{w}_k^\star$，且满足互补松弛条件 $q_{k,i}^\star [J_{k,i}(\mathbf{P}, \mathbf{w}_k^\star) - v_k(\mathbf{P})] = 0$ 及驻点条件 $\mathbf{R}_k(\mathbf{P}, \mathbf{q}_k^\star) \mathbf{w}_k^\star = v_k(\mathbf{P}) \mathbf{h}_{s,k}(\mathbf{P})$，从而全局最优。$\blacksquare$

### 附录 C：CAFO 的数学性质

#### C.1 高效频点筛选

> [!tip] 命题 1
> 对任意可行构型 $\mathbf{P}$、对偶可行向量 $\bar{\mathbf{q}}_k \in \mathcal{Q}$ 及可行合并器 $\bar{\mathbf{w}}_k \in \mathcal{W}_k(\mathbf{P})$，定义 $L_k(\mathbf{P}) = \phi_k(\mathbf{P}, \bar{\mathbf{q}}_k)$ 与 $U_k(\mathbf{P}) = \max_i \bar{\mathbf{w}}_k^{\mathrm{H}} \mathbf{R}_{k,i}(\mathbf{P}) \bar{\mathbf{w}}_k$。任何满足 $U_k(\mathbf{P}) < \max_j L_j(\mathbf{P})$ 的频点都不可能达到全频带最坏情况目标。

*证明：* 由弱对偶性与原可行性有 $L_k(\mathbf{P}) \le v_k(\mathbf{P}) \le U_k(\mathbf{P})$。若 $U_k(\mathbf{P}) < \max_j L_j(\mathbf{P})$，则 $v_k(\mathbf{P}) \le U_k(\mathbf{P}) < \max_j L_j(\mathbf{P}) \le \max_j v_j(\mathbf{P}) = V(\mathbf{P})$，故频点 $k$ 不可能是全频带瓶颈。$\blacksquare$

#### C.2 可靠位置更新

> [!tip] 命题 2
> 设 $\mathbf{P}^{(t)}$ 与 $\mathbf{P}^+$ 为可行构型，$L(\mathbf{P}) = \max_k L_k(\mathbf{P})$，$U(\mathbf{P}) = \max_k U_k(\mathbf{P})$。对 $\Delta_t > 0$，$\alpha_t > 0$，$c_a \in (0, 1)$，若 $U(\mathbf{P}^+) \le L(\mathbf{P}^{(t)}) - c_a \alpha_t \Delta_t$，则 $V(\mathbf{P}^+) \le V(\mathbf{P}^{(t)}) - c_a \alpha_t \Delta_t < V(\mathbf{P}^{(t)})$，且无需精确内层优化即可恢复可行接收合并器。

*证明：* 由命题 1 得 $V(\mathbf{P}^+) \le U(\mathbf{P}^+) \le L(\mathbf{P}^{(t)}) - c_a \alpha_t \Delta_t \le V(\mathbf{P}^{(t)}) - c_a \alpha_t \Delta_t < V(\mathbf{P}^{(t)})$。对缓存合并器 $\widetilde{\mathbf{w}}_k$，按 $\bar{\mathbf{w}}_k^+ = \frac{\widetilde{\mathbf{w}}_k}{\mathbf{h}_{s,k}^{\mathrm{H}}(\mathbf{P}^+) \widetilde{\mathbf{w}}_k}$（分母非零时；否则取 $\mathbf{h}_{s,k}(\mathbf{P}^+)/\|\mathbf{h}_{s,k}(\mathbf{P}^+)\|_2^2$）构造，即可保证无失真约束并满足认证上界。$\blacksquare$

#### C.3 非精确内层优化的影响

设传统全频点 SQP 在当前与试验构型处的内层误差为 $e_t, e_+ \ge 0$，即 $\widehat{V}_t = V(\mathbf{P}^{(t)}) + e_t$，$\widehat{V}_+ = V(\mathbf{P}^+) + e_+$。代入数值 Armijo 条件得
$$
V(\mathbf{P}^+) - V(\mathbf{P}^{(t)}) \le -c_a \alpha_t \Delta_t + e_t - e_+. \tag{C.5}
$$
可见接受判定依赖于内层误差之差：当 $e_+ > e_t$ 时，条件变严，可能拒绝满足精确充分下降条件的候选步；而 CAFO 的认证条件通过有效原对偶界保证充分下降，无需精确内层解。