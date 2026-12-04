# DOA 不确定条件下可移动天线辅助的鲁棒宽带抗干扰接收

Jiaqi Xiong, Jiangbo Si, Jiale Bai, Zan Li, and Naofal Al-Dhahir

通讯作者：Jiangbo Si。

## 摘要

可移动天线（MA）使接收机能够调整阵列几何结构以改善干扰抑制性能。已有接收端 MA 抗干扰研究主要考虑窄带信道。在宽带多径信道中，路径时延差异导致干扰分量之间的相对相位随频率变化。因此，在某一频率有效抑制干扰的阵列几何结构，在另一频率可能产生较大的残余干扰。干扰路径的到达方向（DOA）估计误差进一步增加了全频带共享阵列几何结构的选择难度。为解决这一问题，本文提出一种干扰路径 DOA 误差有界条件下的宽带上行鲁棒 MA 接收设计，联合优化全频带共享的天线位置和各频点的接收合并权值，最大化所有采样频点与 DOA 设计场景组合下的最小输出信干噪比（SINR）。对于给定阵列几何结构，各频点的鲁棒合并问题可独立求解。本文提出可认证主动频点优化（CAFO）算法，以降低位置优化过程中重复求解这些子问题的开销。CAFO 利用各频点的原始—对偶界识别可能决定当前几何结构最坏情况代价的频点，并利用全频带上下界验证试探位置的充分下降。仿真表明，全频带位置优化比中心频点位置优化获得更高的平均最坏情况输出 SINR。与全频点序列二次规划相比，CAFO 在获得相近最坏情况输出 SINR 的同时显著缩短设计时间。

## 关键词

文章投稿、IEEE、IEEEtran、期刊、LaTeX、论文、模板、排版。（原稿模板关键词）

## I. 引言

第六代（6G）及未来无线网络需要在有限时频资源下为日益增多的设备提供可靠、高速的宽带接入。在上行链路中，多天线基站（BS）可利用空间响应差异分离占用相同时频资源的用户，实现多用户多输入多输出（MU-MIMO）接收。增加阵元可提供更多空间自由度，但全数字阵列也需要更多射频链和基带处理开销，从而增加硬件成本和功耗 [irshad2026wideband]。空间滤波是无线网络抗干扰的一种方法 [pirayesh2022survey]。在阵元数量固定时，接收机可自适应调整合并权值以抑制干扰 [frost1972algorithm]，例如大规模 MIMO 上行抗干扰接收 [do2018jamming] 及毫米波大规模 MIMO 中基于方向的干扰检测与抑制 [bagherinejad2021direction]。然而，当固定阵列上期望信号与干扰的空间响应相似时，抑制干扰的合并权值也可能衰减期望信号。

可移动天线（MA）能够在阵元数量不变的情况下，根据传播和干扰条件调整阵列几何结构 [zhu2024opportunities, zhu2026tutorial]。每个阵元可在有限区域内移动，改变各传播路径在该阵元处的相位，进而改变期望信号与干扰的空间响应 [zhu2024model, ning2025architectures]。相关技术包括利用不同位置衰落差异选择接收端口的流体天线系统（FAS）[wong2021fluid, wong2022fama]，以及通过调整表面响应改变传播信道的可重构智能表面（RIS）[irshad2026wideband]。对于 MA 接收机，使期望信号与干扰更易区分的几何结构能够帮助合并器更有效地抑制干扰。选择这种结构需要比较候选位置的接收性能；在基于模型的设计中，这依赖于接收机可获得的信道状态信息（CSI）。

### A. 相关工作

在完美 CSI 条件下，已有研究针对窄带与宽带 MA 系统开展天线位置优化。窄带场景中，Ma 等人刻画了优化天线位置可实现的 MIMO 信道容量 [ma2024capacity]。联合设计天线位置与波束成形权值还可在期望方向保持阵列增益、在非期望方向形成零陷 [zhu2023null]，以及形成多波束 [ma2024multibeam]。对于多用户上行接收，Xiao 等人联合优化基站天线位置、接收合并权值与用户发射功率，以最大化用户间的最小可达速率 [xiao2024uplink]。宽带系统中，所有子载波共享天线位置，因此位置优化必须考虑各子载波的信道响应。Zhu 等人联合优化收发天线位置和子载波功率分配，以最大化频率选择性信道上的可达速率 [zhu2024wideband]。对于多用户 MISO-OFDM 下行，Zheng 等人联合优化所有子载波共享的天线位置与各子载波发射波束成形器，以最大化平均速率 [zheng2026ofdm]。

当天线位置优化所需 CSI 不完美时，已有研究主要采取两类方法。第一类是估计信道并根据估计结果选择天线位置。MA 系统可通过少量位置的测量估计多径参数并重构其他候选位置的信道 [ma2023cs, xiao2024cs]；宽带系统的重构还涵盖各子载波频率响应 [xiao2026widebandcs]。例如，Dong 等人利用跨频率与位置重构的信道响应选择宽带 FAS 接收端口，以最大化最弱子载波的信道增益 [dong2026wbfasspatial]。第二类是在位置优化中显式考虑 CSI 不确定性。Ma 等人在 MISO 系统的位置优化中考虑范数有界及随机 CSI 误差 [ma2025robust]，Ni 等人在多用户下行资源分配中引入角度不确定性 [ni2026angular]。

与本文更密切相关的两项研究考虑 MA 接收端干扰抑制。Su 等人利用神经网络根据不完美干扰 DOA 估计选择天线位置，并采用迫零合并 [su2026jamming]。Chen 等人考虑未知干扰信道，利用当前位置接收信号的样本协方差更新位置并计算最小方差无失真响应（MVDR）合并权值 [chen2026ptrso]。两项研究均使用窄带阵列模型。对于宽带接收机，在干扰路径 DOA 不确定时，如何选择支持跨频率有效抗干扰的公共阵列几何结构仍不明确。

### B. 研究动机与贡献

宽带接收中，同一干扰机经不同路径到达的信号在阵列处相干叠加。路径时延差异使相对相位随频率变化，DOA 误差也影响天线移动时预测的各路径空间相位。因此，在估计 DOA 下某频点残余干扰较低的几何结构，在实际 DOA 或其他频点可能抑制较弱。尽管接收合并权值可逐频点调整，所有频点仍共享同一物理阵列。改善某频点的天线移动可能使另一频点对 DOA 误差更敏感。本文考虑干扰路径 DOA 有界误差，联合设计天线位置与逐频点接收合并器，最大化采样频点及允许路径 DOA 组合下的最坏情况输出 SINR。主要贡献如下。

- 建立单干扰机多条相干传播路径下的鲁棒宽带 MA 接收问题。各频点干扰信道同时考虑路径时延导致的相位差和依赖 DOA 与天线位置的空间相位。在期望信道单位增益且各频点期望信号功率相同的条件下，最大化最坏情况输出 SINR 等价于最小化最坏情况输出干扰加噪声功率。固定几何结构后，各频点鲁棒合并可独立求解，其最优值中的最大值决定全频带代价。

- 提出利用逐频点原始与对偶界的 CAFO 位置优化算法。天线移动时决定全频带代价的频点可能变化，因此每个试探位置均高精度求解所有频点的鲁棒合并问题代价较高。针对有限 DOA 设计场景，从可行合并器构造上界，从对偶可行解构造下界。若某频点上界低于另一频点下界，则前者不可能决定当前几何结构的全频带代价。CAFO 利用此条件筛选需要精确内层求解的频点，并通过比较试探位置全频带上界与当前位置全频带下界推导位置更新的充分接受条件。满足条件时，即使内层合并问题仅近似求解，更新也能降低全频带代价。

- 通过大量仿真评估提出的鲁棒宽带 MA 接收方案。与固定阵列相比，位置优化改善全频带最坏情况接收性能。在代表性带宽下，全频带位置优化比中心频点优化提高平均最坏情况输出 SINR 约 3.7 dB。干扰路径 DOA 估计不完美时，显式考虑不确定性可缓解仅使用标称 DOA 的性能损失。相较全频点 SQP，CAFO 将设计时间中位数降低约 64.5%，最坏情况输出 SINR 中位数仅相差 0.04 dB。总体而言，所提方案改善了不确定干扰 DOA 下的宽带接收可靠性，并减少接收机设计的计算量和时间。

本文其余部分安排如下：第二节介绍宽带多径系统模型和干扰路径 DOA 不确定性模型；第三节建立天线位置与接收合并联合优化问题并提出 CAFO 算法；第四节通过数值仿真评估设计；第五节总结全文。

**符号说明：** 粗体小写和大写字母分别表示向量和矩阵。上标 $(\cdot)^{\mathsf T}$ 和 $(\cdot)^{\mathrm H}$ 分别表示转置和共轭转置。$\|\cdot\|_2$、$\mathbb R$ 和 $\mathbb C$ 分别表示欧氏范数、实数集和复数集。

## II. 系统模型

本节介绍图 1 所示的宽带 MA 辅助抗干扰接收系统，随后给出频率选择性多径信道模型、干扰 DOA 不确定性及最坏情况接收性能指标。

### A. 可移动天线宽带接收机

本文考虑图 1 所示的 MA 宽带抗干扰接收系统，包括一个发射机、一个干扰机及配备 $M$ 个 MA 的接收机。发射机发送单数据流，干扰机发送干扰信号，两种信号均经多条传播路径到达接收机。图中建筑物和车辆表示散射体。

由于干扰机与接收机非协作，接收机无法直接获取干扰路径的准确 DOA。尽管可从接收信号估计 DOA，估计值仍可能偏离真实值。因此假设各干扰路径 DOA 位于其估计值附近的有界区间内。

为抑制干扰，接收 MA 可在二维区域内独立移动。接收机采用全数字架构。位置一旦确定，在接收期间保持固定且由整个工作频带共享；各频点分别设计数字合并权值。

**图 1.** 干扰 DOA 不确定条件下的宽带 MA 辅助抗干扰系统模型。

![](0.pdf)

令 $\boldsymbol{p}_m=[x_m,y_m]^{\mathsf T}\in\mathbb R^2$ 为第 $m$ 个 MA 的位置，$\boldsymbol{P}=[\boldsymbol{p}_1,\ldots,\boldsymbol{p}_M]^{\mathsf T}\in\mathbb R^{M\times2}$ 为天线坐标矩阵。可行位置集合为

$$
\begin{aligned}
			\mathcal P=\big\{\boldsymbol{P}:\;&\boldsymbol{p}_m\in\mathcal R,\ \forall m,\\
			&\|\boldsymbol{p}_m-\boldsymbol{p}_n\|_2\ge d_{\min},\ \forall m<n\big\},
		\end{aligned}
\tag{1}
$$

其中 $\mathcal R=[-A/2,A/2]\times[-A/2,A/2]$ 为边长 $A$ 的正方形移动区域，$d_{\min}$ 为最小阵元间距。

令 $f_c$ 和 $B$ 分别为中心频率与工作带宽。宽带信道定义于连续频率区间 $[f_c-B/2,f_c+B/2]$。数值评估采用 $K$ 个均匀分布的采样频点：

$$
f_k=f_c-\frac{B}{2}
        +\frac{(k-1)B}{K-1},
        \quad k=1,\ldots,K.
\tag{2}
$$

在远场平面波模型下，导向矢量为

$$
\boldsymbol{a}(f,\theta;\boldsymbol{P})
		=\left[\exp\!\left(\mathrm{j}\frac{2\pi f}{c}
		\boldsymbol{p}_m^{\mathrm T}\boldsymbol{u}(\theta)\right)\right]_{m=1}^{M},
\tag{3}
$$

其中 $c$ 为传播速度，$\boldsymbol{u}(\theta)=[\cos\theta,\sin\theta]^{\mathrm T}$。本文考虑方位角 DOA 不确定性，假设俯仰角固定。

### B. 频率选择性多径信道

期望信号与干扰信号均经历相干多径传播。对于 $q\in\{s,j\}$，令 $L_q$ 为路径数，$\alpha_{q,\ell}$、$\tau_{q,\ell}$ 和 $\theta_{q,\ell}$ 分别为第 $\ell$ 条路径的复增益、传播时延和方位角。频点 $f_k$ 的信道矢量为

$$
\begin{aligned}
			\boldsymbol{h}_{q,k}(\boldsymbol{P})
			=\sum_{\ell=1}^{L_q}&\alpha_{q,\ell}
			\exp\!\left[-\mathrm{j}2\pi(f_k-f_c)\tau_{q,\ell}\right]\\[-1pt]
			&\times\boldsymbol{a}(f_k,\theta_{q,\ell};\boldsymbol{P}).
		\end{aligned}
\tag{4}
$$

各传播时延对应的中心频率相位已吸收入 $\alpha_{q,\ell}$。

假设期望信号 CSI 已知，而干扰多径分量 DOA 估计不完美。具体而言，第 $\ell$ 条干扰路径实际 DOA 建模为

$$
\theta_{j,\ell}=\widehat{\theta}_{j,\ell}+\delta_\ell,
		\qquad |\delta_\ell|\leq\Delta,\quad \ell=1,\ldots,L_j,
\tag{5}
$$

其中 $\widehat{\theta}_{j,\ell}$ 和 $\delta_\ell$ 分别表示标称 DOA 与估计误差。为单独研究 DOA 估计误差的影响，假设其余干扰信道参数已知。令 $\boldsymbol{\delta}=[\delta_1,\ldots,\delta_{L_j}]^{\mathsf T}$ 为联合 DOA 误差矢量。不确定性集合为

$$
\mathcal U(\Delta)=\left\{\boldsymbol{\delta}\in\mathbb R^{L_j}:
		|\delta_\ell|\leq\Delta,\ \forall\ell\right\}.
\tag{6}
$$

各干扰路径的 DOA 误差由所有采样频点共享。

### C. 接收信号与最坏情况 SINR

第 $k$ 个采样频点的接收矢量建模为

$$
\begin{aligned}
			\boldsymbol{y}_k={}&\sqrt{P_s}\,\boldsymbol{h}_{s,k}(\boldsymbol{P})s_k\\
			&+\sqrt{P_j}\,\boldsymbol{h}_{j,k}(\boldsymbol{P},\boldsymbol{\delta})j_k
			+\boldsymbol{n}_k,
		\end{aligned}
\tag{7}
$$

其中 $P_s$ 和 $P_j$ 分别表示期望信号与干扰功率。假设源信号 $s_k$ 和 $j_k$ 互不相关且具有单位功率，加性噪声满足 $\boldsymbol{n}_k\sim\mathcal{CN}(\boldsymbol 0,\sigma^2\boldsymbol{I}_M)$。

令 $\boldsymbol{w}_k\in\mathbb C^M$ 为频点 $f_k$ 的接收合并矢量。输出 $z_k=\boldsymbol{w}_k^{\mathrm H}\boldsymbol{y}_k$ 的 SINR 为

$$
\gamma_k(\boldsymbol{P},\boldsymbol{w}_k,\boldsymbol{\delta})=
		\frac{P_s\big|\boldsymbol{w}_k^{\mathrm H}\boldsymbol{h}_{s,k}(\boldsymbol{P})\big|^2}
		{P_j\big|\boldsymbol{w}_k^{\mathrm H}\boldsymbol{h}_{j,k}(\boldsymbol{P},\boldsymbol{\delta})\big|^2
			+\sigma^2\|\boldsymbol{w}_k\|_2^2}.
\tag{8}
$$

施加无失真响应归一化约束

$$
\boldsymbol{w}_k^{\mathrm H}\boldsymbol{h}_{s,k}(\boldsymbol{P})=1,
		\quad k=1,\ldots,K,
\tag{9}
$$

从而期望信号输出功率为 $P_s$。采样频带的最坏情况 SINR 定义为

$$
\gamma_{\mathrm{wc}}\big(\boldsymbol{P},\{\boldsymbol{w}_k\}\big)
		=\min_{\substack{1\le k\le K\\\boldsymbol{\delta}\in\mathcal U(\Delta)}}
		\gamma_k(\boldsymbol{P},\boldsymbol{w}_k,\boldsymbol{\delta}).
\tag{10}
$$

下一节建立公共 MA 几何结构 $\boldsymbol{P}$ 与频率相关合并矢量 $\{\boldsymbol{w}_k\}_{k=1}^{K}$ 的联合优化问题。

## III. 鲁棒宽带 MA 设计

### A. 问题建模与挑战

基于第二节系统模型，联合优化公共 MA 位置和频率相关接收合并矢量，以最大化工作频带及有界干扰 DOA 不确定性集合上的最坏情况 SINR。优化问题为

$$
\begin{aligned}
    \max_{\boldsymbol{P},\{\boldsymbol{w}_k\}}
    \quad&
    \min_{\substack{1\le k\le K\\
    \boldsymbol{\delta}\in\mathcal U(\Delta)}}
    \gamma_k(\boldsymbol{P},\boldsymbol{w}_k,
    \boldsymbol{\delta})\\
    \mathrm{s.t.}\quad&
    \boldsymbol{P}\in\mathcal P,\\
    &
    \boldsymbol{w}_k^{\mathrm H}
    \boldsymbol{h}_{s,k}(\boldsymbol{P})=1,
    \quad \forall k.
    \end{aligned}
\tag{11}
$$

所有采样频点共享相同 MA 几何结构 $\boldsymbol{P}$，但各自独立设计合并矢量 $\boldsymbol{w}_k$。

无失真响应约束下，期望信号输出功率固定为 $P_s$。定义干扰加噪声协方差矩阵及相应输出功率为

$$
\begin{aligned}
    \boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{\delta})
    ={}&
    P_j\boldsymbol{h}_{j,k}(\boldsymbol{P},\boldsymbol{\delta})
    \boldsymbol{h}_{j,k}^{\mathrm H}
    (\boldsymbol{P},\boldsymbol{\delta})
    +\sigma^2\boldsymbol{I},\\
    J_k(\boldsymbol{P},\boldsymbol{w}_k,\boldsymbol{\delta})
    ={}&
    \boldsymbol{w}_k^{\mathrm H}
    \boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{\delta})
    \boldsymbol{w}_k.
    \end{aligned}
\tag{12}
$$

因此 SINR 可表示为 $\gamma_k=P_s/J_k$。由于 $P_s$ 为常数且 $J_k>0$，最大化最坏情况 SINR 等价于最小化最大输出干扰加噪声功率。问题 (11) 可等价改写为

$$
\begin{aligned}
    \min_{\boldsymbol{P},\{\boldsymbol{w}_k\}}
    \quad&
    \max_{\substack{1\le k\le K\\
    \boldsymbol{\delta}\in\mathcal U(\Delta)}}
    J_k(\boldsymbol{P},\boldsymbol{w}_k,
    \boldsymbol{\delta})\\
    \mathrm{s.t.}\quad&
    \boldsymbol{P}\in\mathcal P,\\
    &
    \boldsymbol{w}_k^{\mathrm H}
    \boldsymbol{h}_{s,k}(\boldsymbol{P})=1,
    \quad \forall k.
    \end{aligned}
\tag{13}
$$

尽管进行了等价重构，问题仍具有挑战性。首先，连续联合 DOA 不确定性需要评估最坏情况干扰。其次，公共 MA 几何结构影响频率相关的期望与干扰信道，导致各频点位置敏感性之间的竞争。第三，最小阵元间距约束引入非凸性，最坏频点与 DOA 实现的切换可能导致目标非光滑。

此外，每次 MA 位置更新通常需要重复优化所有频点的鲁棒合并，产生大量计算开销。这促使我们利用频点可分离性及鲁棒合并的对偶结构进行重构。

### B. 问题结构重构

为使连续 DOA 不确定性问题可处理，引入有限联合 DOA 误差场景集合 $\mathcal D=\{\boldsymbol{\delta}^{(i)}\}_{i=1}^{N_d}\subset\mathcal U(\Delta)$。每个场景指定所有干扰路径的 DOA 误差，并由所有采样频点共享。定义 $\boldsymbol{R}_{k,i}(\boldsymbol{P})=\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{\delta}^{(i)})$ 和 $J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k)=\boldsymbol{w}_k^{\mathrm H}\boldsymbol{R}_{k,i}(\boldsymbol{P})\boldsymbol{w}_k$，得到问题 (13) 的有限场景近似：

$$
\begin{aligned}
\min_{\boldsymbol{P},\{\boldsymbol{w}_k\}}\quad&
\max_{\substack{1\le k\le K\\1\le i\le N_d}}
J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k)\\
\mathrm{s.t.}\quad&
\boldsymbol{P}\in\mathcal P,\\
&
\boldsymbol{w}_k^{\mathrm H}
\boldsymbol{h}_{s,k}(\boldsymbol{P})=1,\quad\forall k.
\end{aligned}
\tag{14}
$$

场景离散化是对连续不确定性集合的近似；后续重构对于所得有限场景问题是严格等价的。

虽然各频点共享 MA 位置，但固定 $\boldsymbol{P}$ 后合并约束彼此独立。令 $\mathcal W_k(\boldsymbol{P})=\{\boldsymbol{w}_k:\boldsymbol{w}_k^{\mathrm H}\boldsymbol{h}_{s,k}(\boldsymbol{P})=1\}$，并定义频点 $f_k$ 的最优鲁棒输出功率为

$$
v_k(\boldsymbol{P})
=
\min_{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})}
\max_{1\le i\le N_d}
J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k).
\tag{15}
$$

由不同采样频点合并变量的独立性可得

$$
\begin{aligned}
&\min_{\{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})\}}
\max_{k,i}J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k)\\
&\qquad=\max_{1\le k\le K}v_k(\boldsymbol{P}).
\end{aligned}
\tag{16}
$$

证明见附录 A。因此固定任意 MA 几何结构后，可逐频点独立优化合并矢量。

接下来需要计算涉及多个竞争性最坏 DOA 场景的 $v_k(\boldsymbol{P})$。固定 $\boldsymbol{P}$ 后，单频点问题具有如下凸上图形式：

$$
\begin{aligned}
\min_{\boldsymbol{w}_k,t_k}\quad&t_k\\
\mathrm{s.t.}\quad&
\boldsymbol{w}_k^{\mathrm H}
\boldsymbol{R}_{k,i}(\boldsymbol{P})
\boldsymbol{w}_k\le t_k,\quad\forall i,\\
&
\boldsymbol{w}_k^{\mathrm H}
\boldsymbol{h}_{s,k}(\boldsymbol{P})=1.
\end{aligned}
\tag{17}
$$

由于 $\boldsymbol{R}_{k,i}(\boldsymbol{P})\succ\boldsymbol 0$，且当 $\boldsymbol{h}_{s,k}(\boldsymbol{P})\neq\boldsymbol 0$ 时满足 Slater 条件，故强对偶成立。

引入场景乘子 $\boldsymbol{q}_k$，得到

$$
\begin{aligned}
\mathcal Q
&=\left\{\boldsymbol{q}_k\in\mathbb R_+^{N_d}:
\sum_{i=1}^{N_d}q_{k,i}=1\right\},\\
\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k)
&=\sum_{i=1}^{N_d}
q_{k,i}\boldsymbol{R}_{k,i}(\boldsymbol{P}).
\end{aligned}
\tag{18}
$$

对于任意 $\boldsymbol{q}_k\in\mathcal Q$，相应加权合并问题具有如下 MVDR 解：

$$
\boldsymbol{w}_k(\boldsymbol{P},\boldsymbol{q}_k)
=
\frac{\boldsymbol{R}_k^{-1}\boldsymbol{h}_{s,k}}
{\boldsymbol{h}_{s,k}^{\mathrm H}
\boldsymbol{R}_k^{-1}\boldsymbol{h}_{s,k}},
\tag{19}
$$

为简洁起见，省略 $\boldsymbol{R}_k$ 和 $\boldsymbol{h}_{s,k}$ 的自变量。其最优值为

$$
\phi_k(\boldsymbol{P},\boldsymbol{q}_k)
=
\frac{1}{
\boldsymbol{h}_{s,k}^{\mathrm H}
\boldsymbol{R}_k^{-1}\boldsymbol{h}_{s,k}
}.
\tag{20}
$$

因此，由强对偶性可得

$$
v_k(\boldsymbol{P})
=
\max_{\boldsymbol{q}_k\in\mathcal Q}
\phi_k(\boldsymbol{P},\boldsymbol{q}_k).
\tag{21}
$$

将最优对偶解 $\boldsymbol{q}_k^\star$ 代入式 (19) 可恢复最优合并矢量。包含 KKT 最优性条件的详细证明见附录 B。

结合逐频点分解与强对偶重构，有限场景问题化为

$$
\begin{aligned}
\min_{\boldsymbol{P}\in\mathcal P}\quad&
V(\boldsymbol{P}),\\
V(\boldsymbol{P})
={}&
\max_{1\le k\le K}
\max_{\boldsymbol{q}_k\in\mathcal Q}
\phi_k(\boldsymbol{P},\boldsymbol{q}_k).
\end{aligned}
\tag{22}
$$

该重构消除了显式合并变量，同时保留各固定 MA 几何结构的最优鲁棒响应。然而，由于几何约束以及最坏频点和对偶解的切换，位置优化仍非凸且可能非光滑。此外，迭代更新位置时重复求解所有采样频点的鲁棒合并问题会产生大量计算开销。

为应对上述挑战，利用鲁棒合并子问题的强对偶重构推导其最优值的可计算上下界。这些界支持可认证频点筛选及选择性精化，无需完整求解每个内层子问题。在此基础上提出 CAFO 算法，自适应识别潜在瓶颈频点并选择性精化鲁棒合并子问题，降低宽带 MA 位置优化计算开销。

### C. 所提可认证主动频点优化算法

宽带 MA 接收的主要挑战源于共享阵列几何结构和最坏频点性能准则。位置更新影响所有频点的鲁棒接收性能，并可能改变全频带瓶颈。因此位置优化既要改善当前瓶颈，又要识别新出现的瓶颈。

传统全频点 SQP 通过求解所有频点的鲁棒合并问题评估每个试探几何结构。该方法考虑跨频点瓶颈迁移，但在线搜索中需要重复进行内层优化。然而，仅部分频点可能决定当前最坏情况目标。因此，在不遗漏潜在瓶颈的情况下减少不必要的内层求解对计算效率至关重要。

内层解的精度也影响外层位置更新。传统 SQP 利用数值内层解评估试探位置并采用 Armijo 线搜索准则。不精确内层优化可能高估试探目标。附录 C 的分析表明，数值 Armijo 条件依赖于当前与试探几何结构的内层优化误差之差。试探位置误差较大时接受条件更严格，可能保守地拒绝满足精确充分下降条件的试探。因此内层优化同时影响计算开销和外层更新可靠性。

为此，本文提出包含两种互补机制的 CAFO 算法。第一种是**高效频点筛选**，利用原始—对偶界识别可能决定当前几何结构最坏情况目标的频点。在每轮外层迭代开始时构建工作集，减少不必要的内层精化及位置梯度评估。

第二种是**可靠位置更新**。利用当前位置下界与试探位置上界，即使内层求解不精确，也可保证被接受更新满足充分下降。所有采样频点均参与试探接受测试。回溯期间工作集和搜索方向保持不变；精化试探频点子问题时更新其上下界与可行合并器，而不重新构建位置更新 QP。

#### 1) 高效频点筛选

令 $\boldsymbol{x}=\operatorname{vec}(\boldsymbol{P})/\lambda_c\in\mathbb R^{2M}$，其中 $\lambda_c=c/f_c$。对每个频点，考虑对偶可行矢量 $\bar{\boldsymbol{q}}_k\in\mathcal Q$ 和无失真合并器 $\bar{\boldsymbol{w}}_k\in\mathcal W_k(\boldsymbol{x})$。定义

$$
\begin{aligned}
L_k(\boldsymbol{x})
&\triangleq\phi_k(\boldsymbol{x},\bar{\boldsymbol{q}}_k)
\le v_k(\boldsymbol{x}),\\
U_k(\boldsymbol{x})
&\triangleq\max_{1\le i\le N_d}
\bar{\boldsymbol{w}}_k^{\mathrm H}
\boldsymbol{R}_{k,i}(\boldsymbol{x})\bar{\boldsymbol{w}}_k
\ge v_k(\boldsymbol{x}).
\end{aligned}
\tag{23}
$$

这些界仅需要原始和对偶可行变量。由于 $\mathcal Q$ 与几何结构无关，缓存的对偶矢量在位置更新后仍可行；缓存的合并器可归一化以满足新的无失真约束。因此无需完整求解所有内层问题即可更新上下界。

令 $L(\boldsymbol{x})=\max_k L_k(\boldsymbol{x})$ 和 $U(\boldsymbol{x})=\max_k U_k(\boldsymbol{x})$。由于 $L(\boldsymbol{x})\le V(\boldsymbol{x})\le U(\boldsymbol{x})$，有

$$
U_k(\boldsymbol{x})<L(\boldsymbol{x})
\quad\Longrightarrow\quad
k\notin\arg\max_j v_j(\boldsymbol{x}).
\tag{24}
$$

根据命题 1，满足式 (24) 的频点可从当前最坏频点集合中安全排除。证明见附录 C。

维护工作频点集合

$$
\mathcal{A}_t=\left\{k:\;
U_k(\boldsymbol{x}^{(t)})\ge
L(\boldsymbol{x}^{(t)})-\epsilon_t\right\},
\quad\epsilon_t\ge0.
\tag{25}
$$

该集合包含所有当前最坏频点，并保留额外的近瓶颈候选频点。当需要更紧的界或位置敏感性时，选择性精化内层解。

#### 2) 可靠位置更新

令 $\boldsymbol{x}_m$ 为第 $m$ 个天线的归一化位置，坐标为 $x_{m,d}=p_{m,d}/\lambda_c$，$\boldsymbol{x}$ 堆叠全部 $M$ 个归一化位置。导向系数 $a_m(f_k,\theta;\boldsymbol{x})$ 在物理位置 $\lambda_c\boldsymbol{x}_m$ 处计算。

对于固定可行对偶矢量 $\boldsymbol{q}_k$，当 $\boldsymbol{h}_{s,k}(\boldsymbol{x})\ne\boldsymbol0$ 时，函数 $\phi_k(\boldsymbol{x},\boldsymbol{q}_k)$ 可微。其关于坐标 $x_r$ 的导数为

$$
\begin{aligned}
\frac{\partial\phi_k}{\partial x_r}
={}&\boldsymbol{w}_k^{\mathrm H}
\frac{\partial\boldsymbol{R}_k}{\partial x_r}\boldsymbol{w}_k\\
&-2\phi_k\operatorname{Re}\!\left\{
\boldsymbol{w}_k^{\mathrm H}
\frac{\partial\boldsymbol{h}_{s,k}}{\partial x_r}\right\},
\end{aligned}
\tag{26}
$$

其中 $\boldsymbol{w}_k$ 为相同 $\boldsymbol{q}_k$ 对应的式 (19) MVDR 解。导向系数的导数为

$$
\frac{\partial a_m(f_k,\theta;\boldsymbol{x})}{\partial x_{m,d}}
=\mathrm{j}2\pi\frac{f_k}{f_c}
u_d(\theta)a_m(f_k,\theta;\boldsymbol{x}).
\tag{27}
$$

信道与协方差矩阵的导数可由链式法则得到。

在当前已接受位置 $\boldsymbol{x}^{(t)}$，令 $\widehat{\boldsymbol{q}}_{k,t}$ 为 $k\in\mathcal A_t$ 的精化对偶可行矢量。定义 $\ell_{k,t}=\phi_k(\boldsymbol{x}^{(t)},\widehat{\boldsymbol{q}}_{k,t})$ 和 $\boldsymbol{g}_{k,t}=\nabla_{\boldsymbol{x}}\phi_k(\boldsymbol{x}^{(t)},\widehat{\boldsymbol{q}}_{k,t})$。固定对偶矢量时，这些量定义局部一阶模型。通过求解下式获得搜索方向 $\boldsymbol{d}_t$：

$$
\begin{aligned}
\min_{\boldsymbol{d},\eta}\quad&
\eta+\frac{\mu_t}{2}\|\boldsymbol{d}\|_2^2\\
\mathrm{s.t.}\quad&
\ell_{k,t}+\boldsymbol{g}_{k,t}^{\mathrm T}\boldsymbol{d}\le\eta,
\quad k\in\mathcal{A}_t,\\
&\boldsymbol{x}^{(t)}+\boldsymbol{d}\in\mathcal{X}_{\mathrm{box}},\\
&\|\boldsymbol{d}\|_\infty\le\rho_t,\\
&2(\boldsymbol{r}_{mn}^{(t)})^{\mathrm T}
(\boldsymbol{d}_m-\boldsymbol{d}_n)\\
&\quad\ge\bar d_{\min}^{\,2}-\|\boldsymbol{r}_{mn}^{(t)}\|_2^2,
\quad m<n,
\end{aligned}
\tag{28}
$$

其中 $\boldsymbol{r}_{mn}^{(t)}=\boldsymbol{x}_m^{(t)}-\boldsymbol{x}_n^{(t)}$，$\bar d_{\min}=d_{\min}/\lambda_c$，$\mathcal X_{\mathrm{box}}=[-A/(2\lambda_c),A/(2\lambda_c)]^{2M}$。线性化间距约束构成可行集的内近似。从可行位置出发，当 $0\le\alpha\le1$ 时，缩放步长 $\alpha\boldsymbol{d}_t$ 保持区域与间距约束可行。

定义局部模型 $m_t(\boldsymbol{d})=\max_{k\in\mathcal A_t}\{\ell_{k,t}+\boldsymbol{g}_{k,t}^{\mathrm T}\boldsymbol{d}\}$ 及预测下降量 $\Delta_t=m_t(\boldsymbol0)-m_t(\boldsymbol{d}_t)$。当 $\Delta_t>0$ 时，CAFO 评估试探位置 $\boldsymbol{x}^+=\boldsymbol{x}^{(t)}+\alpha\boldsymbol{d}_t$，并计算所有 $K$ 个频点的上下界。回溯期间工作集及方向保持固定。工作集外频点仍可通过试探界影响接受决策。下一轮外层迭代开始时重新构建工作集。

全频点 SQP 的数值 Armijo 比较依赖于当前与试探位置内层求解误差之差，如附录 C-C 所示。对于给定数值接受阈值，即使另一组可行合并器可获得低于阈值的上界，不精确的试探评估仍可能超过该阈值。

CAFO 改为利用当前位置下界与试探位置上界。具体定义 $L_t=L(\boldsymbol{x}^{(t)})$、$U_+=U(\boldsymbol{x}^+)$、$L_+=L(\boldsymbol{x}^+)$，其中 $L$ 与 $U$ 为全频带目标的界。充分下降测试为

$$
U_+\le T_t(\alpha),\qquad
T_t(\alpha)=L_t-c_a\alpha\Delta_t,\qquad 0<c_a<1.
\tag{29}
$$

记 $V_t=V(\boldsymbol{x}^{(t)})$ 和 $V_+=V(\boldsymbol{x}^+)$，则该测试等价于

$$
V_t-V_+
\ge c_a\alpha\Delta_t
  +\underbrace{(V_t-L_t)}_{\text{current lower-bound gap}}
  +\underbrace{(U_+-V_+)}_{\text{trial upper-bound gap}}.
\tag{30}
$$

两个间隙均非负，因此被接受的步长使目标至少下降 $c_a\alpha\Delta_t$。两种间隙决定认证所需的额外下降量。精化可行试探合并器可通过降低 $U_+$ 缩小试探上界间隙。

若 $L_+>T_t(\alpha)$，试探无法满足认证接受条件，予以拒绝。若 $L_+\le T_t(\alpha)<U_+$，CAFO 选择性精化满足 $U_{k,+}>T_t(\alpha)$ 的频点。每次精化后更新相应原始—对偶界和可行合并器，并重新计算全频点极值 $L_+=\max_k L_{k,+}$ 和 $U_+=\max_k U_{k,+}$。保留最优可行原始及对偶迭代值，使同一几何结构下的精化不会提高上界或降低下界。

当接受决策明确或预设有限预算耗尽时停止精化。仅当 $U_+\le T_t(\alpha)$ 时接受试探，否则缩小步长。接受时保留试探缓存，包括产生被接受上界的可行合并器。若无试探被接受，保留当前位置及缓存并缩小信赖域半径。

每轮外层迭代最多求解一次位置更新 QP。工作集 $\mathcal A_t$、方向 $\boldsymbol{d}_t$ 和当前位置下界 $L_t$ 在整个回溯期间固定。工作集外频点可通过其界影响试探接受，但不会加入当前 QP。下一轮外层迭代开始时重新构建工作集。

附录 C 的命题 2 建立充分下降及可行合并器恢复性质。算法 1 总结该流程。

**算法 1：可认证主动频点优化（CAFO）**
- **输入：** 可行初始几何结构、设计场景 $\mathcal D$、外层迭代上限 $T$、有限内层精化预算与容差、$\rho_0>0$、$\mu_t>0$、$0<\beta_\rho<1$、$0<\alpha_{\min}\le1$ 和 $0<c_a<1$。
- **输出：** 选定几何结构 $\boldsymbol{x}^\star$ 和可行合并器 $\{\boldsymbol{w}_k^\star\}_{k=1}^{K}$。
- **步骤**  $U_{\mathrm{best}}\gets+\infty$.
- **遍历** 对每个初始几何结构 $\boldsymbol{x}^{(0)}$
  - **步骤** 初始化 $\rho_0$ 和可行原始—对偶缓存。
  - **遍历** {$t=0,\ldots,T-1$}
    - **步骤** 更新当前位置的所有界，并根据式 (25) 构建 $\mathcal A_t$。
    - **步骤** 在预设预算内精化 $k\in\mathcal A_t$ 的内层解，更新当前位置缓存并构建局部模型。
    - **步骤**  $L_t\gets\max_k L_k(\boldsymbol{x}^{(t)})$.
    - **步骤** 求解一次式 (28)，得到 $\boldsymbol{d}_t$。
    - **步骤**  $\mathrm{accepted}\gets\mathrm{false}$, $\alpha\gets0$.
    - **若** QP 求解成功
      - **步骤**  $\Delta_t\gets m_t(\boldsymbol0)-m_t(\boldsymbol{d}_t)$.
      - **若** {$\Delta_t>0$}
        - **步骤**  $\alpha\gets1$.
      - **结束判断** 
    - **结束判断** 
    - **当** {$\alpha>0$ and $\alpha\ge\alpha_{\min}$}
      - **步骤** 保持 $\mathcal A_t$、$\boldsymbol{d}_t$ 和 $L_t$ 固定。
      - **步骤**  $\boldsymbol{x}^+\gets \boldsymbol{x}^{(t)}+\alpha\boldsymbol{d}_t$.
      - **若** $\boldsymbol{x}^+$ 不可行
        - **步骤**  $\alpha\gets\alpha/2$.
        - **步骤** **继续**。
      - **结束判断** 
      - **步骤** 构建可行试探缓存，并对每个 $k=1,\ldots,K$ 评估 $L_{k,+}$ 和 $U_{k,+}$。
      - **步骤**  $L_+\gets\max_k L_{k,+}$, $U_+\gets\max_k U_{k,+}$.
      - **步骤**  $T_t(\alpha)\gets L_t-c_a\alpha\Delta_t$.
      - **当** $L_+\le T_t(\alpha)<U_+$ 且仍有精化预算
        - **步骤** 选择满足 $U_{k,+}>T_t(\alpha)$ 且仍有精化预算的频点。
        - **步骤** 精化其内层解，更新界和试探缓存，并保留最优可行迭代值。
        - **步骤**  $L_+\gets\max_k L_{k,+}$, $U_+\gets\max_k U_{k,+}$.
      - **结束循环** 
      - **若** {$U_+\le T_t(\alpha)$}
        - **步骤** $\boldsymbol{x}^{(t+1)}\gets\boldsymbol{x}^+$；保留试探缓存。
        - **步骤**  $\rho_{t+1}\gets\rho_t$.
        - **步骤**  $\mathrm{accepted} \gets\mathrm{true}$.
        - **步骤** **跳出循环**。
      - **结束判断** 
      - **步骤**  $\alpha\gets\alpha/2$.
    - **结束循环** 
    - **若** {$\mathrm{accepted}=\mathrm{false}$}
      - **步骤** $\boldsymbol{x}^{(t+1)}\gets\boldsymbol{x}^{(t)}$；保留当前位置缓存。
      - **步骤**  $\rho_{t+1}\gets\beta_\rho\rho_t$.
    - **结束判断** 
  - **结束遍历** 
  - **步骤** 在所有采样频点和 $\mathcal D$ 中的场景上评估保留合并器组的 $U_{\mathrm{end}}$。
  - **若** {$U_{\mathrm{end}}<U_{\mathrm{best}}$}
    - **步骤**  $U_{\mathrm{best}}\gets U_{\mathrm{end}}$.
    - **步骤** 保留 $\boldsymbol{x}^{(T)}$ 及其合并器作为 $\boldsymbol{x}^\star$ 和 $\{\boldsymbol{w}_k^\star\}_{k=1}^{K}$。
  - **结束判断** 
- **结束遍历** 

### D. 计算复杂度

采用稠密矩阵运算分析 CAFO 的串行算术复杂度。令 $a_t=|\mathcal A_t|$ 为外层迭代 $t$ 的工作集大小，$b_t$ 为回溯期间尝试的试探步数，包括因几何可行性检查而拒绝的步长。每轮外层迭代最多尝试一次位置更新 QP。内外层迭代次数显式保留，因为它们取决于信道实现及预设容差。

#### 1) 界评估与内层精化

给定几何结构和频点，生成期望信道及 $N_d$ 个干扰信道场景需 $\mathcal O(ML_s+MN_dL_j)$ 次运算。对可行对偶矢量 $\boldsymbol{q}_k$，构建加权协方差矩阵需 $\mathcal O(N_dM^2)$ 次运算。通过求解 $M$ 维线性系统得到相应对偶值及 MVDR 合并器，稠密分解代价为 $\mathcal O(M^3)$。

对于可行合并器，原始上界计算为

$$
\begin{aligned}
U_k
={}&P_j\max_{1\le i\le N_d}
\left|
\bar{\boldsymbol{w}}_k^{\mathrm H}
\boldsymbol{h}_{j,k}^{(i)}
\right|^2
+
\sigma^2\|\bar{\boldsymbol{w}}_k\|_2^2,
\end{aligned}
\tag{31}
$$

其中 $\boldsymbol{h}_{j,k}^{(i)}$ 表示第 $i$ 个设计场景下的干扰信道。该评估需 $\mathcal O(MN_d)$ 次运算。定义

$$
C_{\mathrm b}
=
ML_s+MN_dL_j+N_dM^2+M^3.
\tag{32}
$$

因此全频点界评估代价为 $\mathcal O(KC_{\mathrm b})$。

内层问题采用对偶单纯形上的带回溯投影梯度上升法精化。固定几何结构时复用信道矢量。每次对偶目标及梯度评估代价为 $\mathcal O(M^3+N_dM^2)$，基于排序的单纯形投影代价为 $\mathcal O(N_d\log N_d)$。定义

$$
C_{\mathrm d}
=
M^3+N_dM^2+N_d\log N_d.
\tag{33}
$$

具有 $I_{\mathrm{in}}$ 次迭代且每次迭代最多 $B_{\mathrm{in}}$ 次回溯尝试的内层求解需要

$$
\mathcal O\!\left(
(1+I_{\mathrm{in}}B_{\mathrm{in}})
C_{\mathrm d}
\right)
\tag{34}
$$

次运算，不包括信道生成。

#### 2) 位置更新

利用移动单个天线仅改变相应信道元素的性质计算位置梯度。已知合并器时，计算单频点全部位置导数需要额外 $\mathcal O(ML_s+MN_dL_j+MN_d)$ 次运算。若允许重新计算合并器，则工作集梯度构建的保守上界为 $\mathcal O(a_tC_{\mathrm b})$。

位置更新 QP 包含 $n=2M+1$ 个实变量。将区域及信赖域约束合并为坐标边界后，线性不等式数量为

$$
n_{\mathrm c,t}
=
a_t+\frac{M(M-1)}{2}+4M.
\tag{35}
$$

对于消去不等式松弛变量的稠密内点法实现，保守算术复杂度估计为 $\mathcal O(Q_t)$，其中

$$
Q_t
=
I_{\mathrm{qp},t}
\left(n^3+n_{\mathrm c,t}n^2\right),
\tag{36}
$$

$I_{\mathrm{qp},t}$ 表示 QP 内部迭代次数。此估计未利用间距约束的稀疏性。

#### 3) 总体复杂度

令 $D_t$ 为第 $t$ 轮迭代中在当前及所有试探几何结构处进行内层精化所需的额外对偶评估和投影步骤总数，包括内层回溯，不包含初始界评估。若通过直接扫描维护全频点极值，每次精化更新产生额外 $\mathcal O(K)$ 代价。因此单轮迭代的保守复杂度上界为

$$
\begin{aligned}
\mathcal O\!\Big(
&(1+b_t)KC_{\mathrm b}
+D_t(C_{\mathrm d}+K)\\
&+a_tC_{\mathrm b}+Q_t
\Big).
\end{aligned}
\tag{37}
$$

四项分别对应全频点界检查、选择性内层精化及界维护、位置梯度构建和单次位置更新 QP。该界也涵盖被拒绝试探步的几何可行性检查。复用当前位置缓存界可减少第一项。

外层迭代结束后，算法 1 不再进行额外内层优化，直接评估保留的合并器组。在最终信道矢量已缓存时，代价为 $\mathcal O(KMN_d)$。对于一个初始几何结构及 $T$ 次外层迭代，总体复杂度上界为

$$
\begin{aligned}
\mathcal O\!\Bigg(
&KC_{\mathrm b}+KMN_d\\
&+\sum_{t=0}^{T-1}
\Big[
(1+b_t)KC_{\mathrm b}
+D_t(C_{\mathrm d}+K)\\
&\hspace{32mm}
+a_tC_{\mathrm b}+Q_t
\Big]
\Bigg).
\end{aligned}
\tag{38}
$$

对于多个初始几何结构，总代价为所有起点代价之和。

作为比较，在当前及试探几何结构处求解每个内层问题的全频点方法，其内层优化代价约为

$$
\mathcal O\!\left(
(1+b_t)K\bar n_{\mathrm d}C_{\mathrm d}
\right)
\tag{39}
$$

此处假设试探评估次数相同，$\bar n_{\mathrm d}$ 为每次内层求解的平均对偶评估和投影步骤数。

CAFO 通过选择性精化减少重复内层优化。较小工作集也减少梯度计算与 QP 频点约束数量。然而仍保留全频点界检查。因此计算节省取决于实际工作集大小和精化开销，不能保证比全频点方法具有更低的最坏情况渐近复杂度阶。

## IV. 数值结果

评估带宽、干扰功率和 DOA 不确定性变化时，天线位置选择对全频带最坏情况输出 SINR 的影响。随后从接收性能和设计时间两方面比较 CAFO 与全频点 SQP 基准，并考察频点筛选及基于界的位置更新带来的计算节省。

### A. 仿真设置

考虑单用户上行，包含一个期望发射机、一个干扰机及配备 $M=4$ 个 MA 的接收机。两种信号均经多条传播路径到达接收机。接收天线可在边长 $A=0.28$ m（$A/\lambda_c\approx1.54$）的公共正方形区域内移动，其中 $\lambda_c=c/f_c$ 为 $f_c=1.65$ GHz 对应波长。最小天线间距为 $d_{\min}=\lambda_c/2$。对于工作带宽 $B>0$，在从 $f_c-B/2$ 到 $f_c+B/2$（含两端）的 $K=64$ 个均匀频点上评估接收机。所有频点共享天线位置，但各有独立接收合并器。

期望信号与干扰信号各经三条路径传播。同一信号源的路径分量在各天线及频点处相干叠加。接收机已知期望信道以及干扰路径增益和时延。各干扰路径 DOA 估计误差有界，半宽为 $\Delta=5^\circ$。每个 DOA 误差场景为各干扰路径指定一个角度偏移，且整个频带共享这些偏移。干扰路径时延跨度为 50 ns。设期望源功率 $P_s=1$，各接收天线噪声方差 $\sigma^2=0.4$。带宽扫描与消融实验使用 $P_j=100$，对应源端干信比 $10\log_{10}(P_j/P_s)=20$ dB。

带宽扫描与消融实验采用 100 次信道实现。各次实现的标称路径角度与时延固定，非主导路径增益相位独立抽取。鲁棒设计使用 48 个联合 DOA 误差场景。采用独立审核集评估各设计，包含独立抽取的角度偏移及所有联合角度角点。对每次实现，先取采样频点与审核场景上的最小输出 SINR，再对各次实现的 dB 值求平均，得到平均联合最坏情况 SINR。经验接收成功率定义为联合最坏情况 SINR 不低于 0 dB 的测试实现比例。

### B. 全频带天线位置优化的影响

**图 2.** DOA 不确定性鲁棒性：（a）平均联合最坏情况 SINR 随 DOA 不确定性半宽变化；（b）0 dB SINR 阈值下的接收成功率随 DOA 不确定性半宽变化。

![](Figures/fig_2_doa_robustness.pdf)

**图 3.** 宽带接收性能：（a）代表性信道实现下 300 MHz 频带内逐频点最坏情况 SINR；（b）干扰路径时延跨度固定为 50 ns 时，平均联合最坏情况 SINR 随工作带宽变化。

![](Figures/fig_4_fullband_sinr_and_bandwidth.pdf)

图 3(a) 展示 64 个频点各自在审核 DOA 场景上的最坏情况 SINR。这些频点的最小 SINR 决定该信道实现的联合最坏情况 SINR。Center-MA-Robust 在 1.615 GHz 处 SINR 接近 8 dB，但在 1.529 GHz 处下降至约 -0.5 dB。相比之下，Full-Frequency Robust MA 和 CAFO 最小 SINR 分别约为 2.0 和 1.9 dB，较 Center-MA-Robust 提高约 2.5 和 2.4 dB。这表明单个频点的较高 SINR 并不必然带来更好的全频带最坏情况接收性能。此外，Center-MA-Robust 的最坏频点位于带内而非中心或边缘，突显仅评估少量预定频点的局限性。

图 3(b) 展示平均联合最坏情况 SINR 随工作带宽变化。当 $B=40$ MHz 时，Full-Frequency Robust MA 达到约 2.6 dB，而 Center-MA-Robust 为 -1.1 dB。带宽增至 300 MHz 时，分别降至约 2.0 和 -2.0 dB，性能差距由 3.7 增至 4.0 dB。这是因为带宽增大使不同时延干扰路径间的相对相位变化加剧。因此，中心频点优化的位置可能无法在其他频点有效抑制干扰。CAFO 在所有测试带宽下均接近 Full-Frequency Robust MA，表明频点筛选对宽带鲁棒位置优化有效。

### C. 干扰功率的影响

**图 4.** 源端干信比（J/S）对（a）平均联合最坏情况 SINR 和（b）0 dB SINR 阈值下经验接收成功率的影响。

![](Figures/fig_5_jsr_sweep.pdf)

**图 5.** （a）审核联合最坏情况 SINR 和（b）每次信道实现设计时间的经验累积分布函数。All-Frequency-SQP 是 Full-Frequency Robust MA 基准采用的求解器。

![](Figures/fig_6_cafo_ablation_cdf.pdf)

图 4(a) 展示平均联合最坏情况 SINR 随源端 J/S 变化。随 J/S 增大，所有方案 SINR 下降，而 CAFO 始终接近 Full-Frequency Robust MA。J/S 为 15 dB 时，CAFO 和 Center-MA-Robust 分别达到约 3.4 和 1.4 dB；J/S 为 20 dB 时，分别降至约 1.4 和 -1.8 dB，而 Full-Frequency Robust MA 达到约 1.8 dB。CAFO 相比 Center-MA-Robust 的 3.2 dB SINR 增益体现强干扰下全频带位置优化的优势。

图 4(b) 展示接收成功率随源端 J/S 变化。J/S 为 15 dB 时，Center-MA-Robust、Full-Frequency Robust MA 和 CAFO 成功率均为 100%。20 dB 时两个全频带方案仍保持 100%，而其他四个方案在任何测试实现中均未达到 0 dB SINR 阈值。J/S 增至 25 dB 时，两个全频带方案平均联合最坏情况 SINR 降至约 -2.4 dB，成功率均为零。在测试 J/S 取值中，两者均可在高至 20 dB 时保持所有信道实现接收成功，比 Center-MA-Robust 高 5 dB。

### D. 消融实验与计算开销

图 5(a) 比较四种方法在测试信道实现上的联合最坏情况 SINR 分布。All-Frequency-SQP 和 CAFO 的 SINR 中位数分别约为 2.03 和 1.99 dB。全频带接收性能由最坏频点决定。结果表明，在测试条件下，将精确内层求解集中于潜在瓶颈频点，可获得接近全频点基准的接收性能。两种方法主要差异在 SINR 裕量。例如 CAFO 中联合最坏情况 SINR 低于 1.5 dB 的实现比例略高。但两者在所有测试实现中均达到 0 dB 接收阈值。

图 5(b) 展示位置优化中两种机制的计算节省。频点筛选减少每次位置更新需精确内层求解的频点数，使设计时间中位数由 8.3 s 降至 4.9 s。基于界的位置更新使用现有界判断试探位置是否满足下降条件，单独使用使时间中位数降至 4.2 s。CAFO 结合两种机制进一步降至 2.9 s，说明频点筛选在基于界的位置更新之外提供了额外计算节省。相较 All-Frequency-SQP，CAFO 将设计时间中位数降低约 65%，联合最坏情况 SINR 中位数仅损失 0.04 dB。

## V. 结论

本文研究干扰路径 DOA 估计误差有界条件下的 MA 宽带接收。采用考虑路径时延和空间相位的宽带多径信道模型，刻画干扰信道响应随频率、接收天线位置和路径 DOA 的变化。在此基础上提出联合设计全频带共享天线位置和逐频点接收合并权值的方法。仿真表明，采用鲁棒合并时，与固定阵列相比，MA 位置优化获得更高的平均最坏情况输出 SINR。显式考虑 DOA 不确定性可缓解仅依赖标称 DOA 所产生的性能下降。对于可移动阵列，全频带位置优化相较中心频点优化进一步改善最坏情况输出 SINR。所提 CAFO 算法减少位置搜索期间需要高精度求解的合并子问题数量，在缩短设计时间的同时实现与全频点 SQP 相近的最坏情况输出 SINR。未来可将该框架扩展至卫星链路和多用户上行，研究多干扰源及期望信号 DOA 分布不确定条件下的联合天线位置与接收合并设计。

## 附录

### 附录 A：频点分解证明

对任意固定可行 MA 几何结构 $\boldsymbol{P}$，定义

$$
G_k(\boldsymbol{w}_k;\boldsymbol{P})
    =
    \max_{1\le i\le N_d}
    J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k).
\tag{40}
$$

根据式 (15)，有

$$
v_k(\boldsymbol{P})
    =
    \min_{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})}
    G_k(\boldsymbol{w}_k;\boldsymbol{P}).
\tag{41}
$$

对于任意可行合并器组 $\{\boldsymbol{w}_k\}_{k=1}^{K}$，每个 $k$ 均满足 $G_k(\boldsymbol{w}_k;\boldsymbol{P})\ge v_k(\boldsymbol{P})$。因此

$$
\begin{aligned}
    &\min_{\{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})\}}
    \max_k G_k(\boldsymbol{w}_k;\boldsymbol{P})\\
    &\qquad\ge
    \max_k v_k(\boldsymbol{P}).
\end{aligned}
\tag{42}
$$

反之，令 $\boldsymbol{w}_k^\star\in\arg\min_{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})}G_k(\boldsymbol{w}_k;\boldsymbol{P})$ 为频点 $f_k$ 的最优合并矢量。由于 $\boldsymbol{h}_{s,k}(\boldsymbol{P})\neq\boldsymbol0$ 且噪声协方差正定，该最小化解存在。

由于各采样频点合并约束独立，联合可行集满足

$$
\mathcal W(\boldsymbol{P})
    =
    \prod_{k=1}^{K}\mathcal W_k(\boldsymbol{P}).
\tag{43}
$$

因此合并器组 $\{\boldsymbol{w}_k^\star\}_{k=1}^{K}$ 联合可行，得到

$$
\begin{aligned}
    &\min_{\{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})\}}
    \max_k G_k(\boldsymbol{w}_k;\boldsymbol{P})\\
    &\qquad\le
    \max_k G_k(\boldsymbol{w}_k^\star;\boldsymbol{P})\\
    &\qquad=
    \max_k v_k(\boldsymbol{P}).
\end{aligned}
\tag{44}
$$

结合式 (42) 和 (44)，得到式 (16)。证毕。

### 附录 B：强对偶及 KKT 条件证明

对任意固定可行 MA 几何结构 $\boldsymbol{P}$ 及频点 $f_k$，考虑式 (17) 的上图形式。由于 $\boldsymbol{R}_{k,i}(\boldsymbol{P})\succ\boldsymbol0$，问题为凸问题。此外，当 $\boldsymbol{h}_{s,k}(\boldsymbol{P})\neq\boldsymbol0$ 时，选择 $\boldsymbol{w}_{k,0}=\boldsymbol{h}_{s,k}(\boldsymbol{P})/\|\boldsymbol{h}_{s,k}(\boldsymbol{P})\|_2^2$ 和 $t_{k,0}>\max_i J_{k,i}(\boldsymbol{P},\boldsymbol{w}_{k,0})$ 得到严格可行点。因此 Slater 条件成立。

为简化符号，以下推导省略对 $\boldsymbol{P}$ 的依赖。引入场景约束的非负乘子 $q_{k,i}\ge0$，并将无失真约束保留在可行集中。所得拉格朗日函数为

$$
\begin{aligned}
\mathcal L_k(\boldsymbol{w}_k,t_k,\boldsymbol{q}_k)
={}&
\left(1-\sum_{i=1}^{N_d}q_{k,i}\right)t_k\\
&+\boldsymbol{w}_k^{\mathrm H}
\left(\sum_{i=1}^{N_d}
q_{k,i}\boldsymbol{R}_{k,i}\right)
\boldsymbol{w}_k.
\end{aligned}
\tag{45}
$$

关于 $t_k\in\mathbb R$ 最小化，仅当 $\sum_iq_{k,i}=1$ 时对偶函数有限。结合 $q_{k,i}\ge0$，得到式 (18) 的单纯形 $\mathcal Q$。因此对任意 $\boldsymbol{q}_k\in\mathcal Q$，对偶函数为

$$
\begin{aligned}
\phi_k(\boldsymbol{P},\boldsymbol{q}_k)
=
\min_{\boldsymbol{w}_k}\quad&
\boldsymbol{w}_k^{\mathrm H}
\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k)
\boldsymbol{w}_k\\
\mathrm{s.t.}\quad&
\boldsymbol{w}_k^{\mathrm H}
\boldsymbol{h}_{s,k}(\boldsymbol{P})=1.
\end{aligned}
\tag{46}
$$

由于 $\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k)\succ\boldsymbol0$，由 Cauchy–Schwarz 不等式可得

$$
\begin{aligned}
1
={}&
\left|
\boldsymbol{w}_k^{\mathrm H}
\boldsymbol{h}_{s,k}
\right|^2\\
\leq{}&
\left(
\boldsymbol{w}_k^{\mathrm H}
\boldsymbol{R}_k
\boldsymbol{w}_k
\right)
\left(
\boldsymbol{h}_{s,k}^{\mathrm H}
\boldsymbol{R}_k^{-1}
\boldsymbol{h}_{s,k}
\right),
\end{aligned}
\tag{47}
$$

其中 $\boldsymbol{R}_k=\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k)$。下式取得等号：

$$
\boldsymbol{w}_k(\boldsymbol{P},\boldsymbol{q}_k)
=
\frac{
\boldsymbol{R}_k^{-1}\boldsymbol{h}_{s,k}
}{
\boldsymbol{h}_{s,k}^{\mathrm H}
\boldsymbol{R}_k^{-1}\boldsymbol{h}_{s,k}
}.
\tag{48}
$$

因此

$$
\phi_k(\boldsymbol{P},\boldsymbol{q}_k)
=
\frac{1}{
\boldsymbol{h}_{s,k}^{\mathrm H}
\boldsymbol{R}_k^{-1}
\boldsymbol{h}_{s,k}
}.
\tag{49}
$$

由凸性与 Slater 条件，强对偶成立。因此

$$
\begin{aligned}
v_k(\boldsymbol{P})
&=
\min_{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})}
\max_i J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k)\\
&=
\max_{\boldsymbol{q}_k\in\mathcal Q}
\phi_k(\boldsymbol{P},\boldsymbol{q}_k),
\end{aligned}
\tag{50}
$$

即得到式 (21)。

最后，令 $\boldsymbol{q}_k^\star$ 和 $\boldsymbol{w}_k^{\mathrm p}$ 分别为最优对偶和原始解。由强对偶性，

$$
\begin{aligned}
v_k(\boldsymbol{P})
&=\min_{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})}
\sum_i q_{k,i}^\star J_{k,i}
(\boldsymbol{P},\boldsymbol{w}_k)\\
&\le \sum_i q_{k,i}^\star J_{k,i}
(\boldsymbol{P},\boldsymbol{w}_k^{\mathrm p})\\
&\le \max_i J_{k,i}
(\boldsymbol{P},\boldsymbol{w}_k^{\mathrm p})\\
&=v_k(\boldsymbol{P}).
\end{aligned}
\tag{51}
$$

因此所有不等式均取等号。由于 $\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k^\star)\succ\boldsymbol0$，加权合并问题具有唯一最小化解，得到

$$
\boldsymbol{w}_k^{\mathrm p}
=
\boldsymbol{w}_k(\boldsymbol{P},\boldsymbol{q}_k^\star)
\triangleq \boldsymbol{w}_k^\star.
\tag{52}
$$

此外，式 (51) 中的等号结合原始和对偶可行性意味着

$$
q_{k,i}^\star
\left[
J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k^\star)
-v_k(\boldsymbol{P})
\right]=0,\quad\forall i.
\tag{53}
$$

由 $\sum_iq_{k,i}^\star=1$ 以及下式可得驻点条件：

$$
\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k^\star)
\boldsymbol{w}_k^\star
=
v_k(\boldsymbol{P})\boldsymbol{h}_{s,k}(\boldsymbol{P}).
\tag{54}
$$

因此恢复的解满足全部 KKT 条件，并且是凸鲁棒合并子问题的全局最优解。证毕。

### 附录 C：CAFO 认证性质

本附录建立有限场景鲁棒优化问题中 CAFO 两种关键机制的数学性质。

#### A. 高效频点筛选

**命题 1：** 对任意可行 MA 几何结构 $\boldsymbol{P}$，考虑可行对偶变量 $\bar{\boldsymbol{q}}_k\in\mathcal Q$ 和接收合并器 $\bar{\boldsymbol{w}}_k\in\mathcal W_k(\boldsymbol{P})$。定义

$$
\begin{aligned}
L_k(\boldsymbol{P})
&=\phi_k(\boldsymbol{P},\bar{\boldsymbol{q}}_k),\\
U_k(\boldsymbol{P})
&=\max_i
\bar{\boldsymbol{w}}_k^{\mathrm H}
\boldsymbol{R}_{k,i}(\boldsymbol{P})
\bar{\boldsymbol{w}}_k.
\end{aligned}
\tag{55}
$$

任何满足 $U_k(\boldsymbol{P})<\max_j L_j(\boldsymbol{P})$ 的频点均无法取得全频带最坏情况目标值。

**证明：** 对任意可行 $\bar{\boldsymbol{q}}_k$，由弱对偶性可得

$$
\begin{aligned}
v_k(\boldsymbol{P})
&=\min_{\boldsymbol{w}_k\in\mathcal W_k}
\max_i J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k)\\
&\ge
\min_{\boldsymbol{w}_k\in\mathcal W_k}
\sum_i\bar q_{k,i}
J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k)\\
&=L_k(\boldsymbol{P}).
\end{aligned}
\tag{56}
$$

原始可行性进一步给出 $v_k(\boldsymbol{P})\le U_k(\boldsymbol{P})$。因此若 $U_k(\boldsymbol{P})<\max_jL_j(\boldsymbol{P})$，则

$$
\begin{aligned}
v_k(\boldsymbol{P})
&\le U_k(\boldsymbol{P})
<\max_jL_j(\boldsymbol{P})\\
&\le\max_jv_j(\boldsymbol{P})
=V(\boldsymbol{P}).
\end{aligned}
\tag{57}
$$

所以频点 $k$ 不可能是几何结构 $\boldsymbol{P}$ 处的全频带瓶颈。证毕。

#### B. 可靠位置更新

**命题 2：** 令 $\boldsymbol{P}^{(t)}$ 和 $\boldsymbol{P}^+$ 为可行 MA 几何结构，定义 $L(\boldsymbol{P})=\max_k L_k(\boldsymbol{P})$ 和 $U(\boldsymbol{P})=\max_k U_k(\boldsymbol{P})$。对于 $\Delta_t>0$、$\alpha_t>0$ 和 $c_a\in(0,1)$，若

$$
U(\boldsymbol{P}^+)
\le L(\boldsymbol{P}^{(t)})
-c_a\alpha_t\Delta_t,
\tag{58}
$$

则

$$
V(\boldsymbol{P}^+)
\le V(\boldsymbol{P}^{(t)})
-c_a\alpha_t\Delta_t
<V(\boldsymbol{P}^{(t)}).
\tag{59}
$$

此外，无需精确内层优化即可恢复可行接收合并器。

**证明：** 由命题 1，$L(\boldsymbol{P})\le V(\boldsymbol{P})\le U(\boldsymbol{P})$。因此

$$
\begin{aligned}
V(\boldsymbol{P}^+)
&\le U(\boldsymbol{P}^+)\\
&\le L(\boldsymbol{P}^{(t)})
-c_a\alpha_t\Delta_t\\
&\le V(\boldsymbol{P}^{(t)})
-c_a\alpha_t\Delta_t\\
&<V(\boldsymbol{P}^{(t)}).
\end{aligned}
\tag{60}
$$

对于缓存合并器 $\widetilde{\boldsymbol{w}}_k$，可在 $\boldsymbol{P}^+$ 处构造如下可行合并器：

$$
\bar{\boldsymbol{w}}_k^+
=
\frac{\widetilde{\boldsymbol{w}}_k}
{\boldsymbol{h}_{s,k}^{\mathrm H}(\boldsymbol{P}^+)
\widetilde{\boldsymbol{w}}_k},
\tag{61}
$$

前提是分母非零。否则，当 $\boldsymbol{h}_{s,k}(\boldsymbol{P}^+)\neq\boldsymbol0$ 时，选择 $\bar{\boldsymbol{w}}_k^+=\boldsymbol{h}_{s,k}(\boldsymbol{P}^+)/\|\boldsymbol{h}_{s,k}(\boldsymbol{P}^+)\|_2^2$。

两种构造均满足 $(\bar{\boldsymbol{w}}_k^+)^{\mathrm H}\boldsymbol{h}_{s,k}(\boldsymbol{P}^+)=1$。当候选上界由这些恢复的合并器构造时，

$$
\begin{aligned}
&\max_{k,i}
J_{k,i}(\boldsymbol{P}^+,\bar{\boldsymbol{w}}_k^+)\\
&\qquad=U(\boldsymbol{P}^+)\\
&\qquad\le L(\boldsymbol{P}^{(t)})
-c_a\alpha_t\Delta_t.
\end{aligned}
\tag{62}
$$

因此恢复的合并器满足无失真约束及经过认证的全频带性能界。证毕。

#### C. 不精确内层优化的影响

传统全频点 SQP 采用数值获得的接收合并器评估试探几何结构。当内层解可行但不精确时，评估目标可表示为

$$
\begin{aligned}
\widehat V_t
&=V(\boldsymbol{P}^{(t)})+e_t,\\
\widehat V_+
&=V(\boldsymbol{P}^+)+e_+,
\end{aligned}
\tag{63}
$$

其中 $e_t,e_+\ge0$ 分别表示当前与候选几何结构的内层优化误差。

将这些表达式代入数值 Armijo 条件，得到

$$
\begin{aligned}
V(\boldsymbol{P}^+)-V(\boldsymbol{P}^{(t)})
\le -c_a\alpha_t\Delta_t+e_t-e_+.
\end{aligned}
\tag{64}
$$

因此数值接受决策取决于内层优化误差之差。当 $e_+>e_t$ 时，条件更严格，可能拒绝满足精确充分下降条件的试探；反之，当 $e_t>e_+$ 时，数值接受可能过于宽松。

式 (58) 的认证条件通过有效原始—对偶界保证充分下降，无需精确内层解。其保守性由当前下界间隙和试探上界间隙决定。选择性精化可收紧这些界，但认证本身并不保证减少试探拒绝次数。
