---
title: Robust Wideband MA-Aided Anti-Jamming Reception Under DOA Uncertainty
tags:
  - Movable-Antenna
  - Wideband
  - Anti-Jamming
  - Robust-Optimization
  - CAFO
status: draft
---

# Robust Wideband MA-Aidna mei yhoued Anti-Jamming Reception Under DOA Uncertainty

> [!abstract] Abstract
> Movable antennas (MAs) enable a receiver to adjust its array geometry for improved interference suppression. Prior studies on interference suppression with movable receive antennas have mainly considered narrowband channels. In wideband multipath channels, differences in path delays cause the relative phases of the jamming components to vary with frequency. An array geometry that effectively suppresses jamming at one frequency may therefore leave substantial residual interference at another. Errors in the estimated directions of arrival (DOAs) of the jamming paths further complicate the choice of a common geometry across the band. To address this problem, we propose a robust MA-aided receiver design for wideband uplink communications with bounded jamming-path DOA errors. We jointly optimize the antenna positions shared across the band and the receive combining weights at each frequency. The objective is to maximize the minimum output signal-to-interference-plus-noise ratio (SINR) over all combinations of sampled frequencies and DOA design scenarios. For a given array geometry, the robust combining problems can be solved independently across frequencies. We propose certified active-frequency optimization (CAFO) to reduce the cost of repeatedly solving these subproblems during position optimization. CAFO uses per-frequency primal–dual bounds to identify frequencies that may determine the worst-case cost at the current geometry. It also uses full-band bounds to verify sufficient decrease at trial geometries. Simulations show that full-band position optimization yields a higher mean worst-case output SINR than center-frequency position optimization. Compared with all-frequency sequential quadratic programming, CAFO substantially reduces design time while achieving a comparable worst-case output SINR.

---

## 1. Introduction

Sixth-generation (6G) and future wireless networks are expected to provide reliable, high-rate broadband access to a growing number of devices with limited time and frequency resources. In the uplink, a base station (BS) equipped with multiple antennas can separate users transmitting on the same time-frequency resources by exploiting differences in their spatial responses. This enables multiuser multiple-input multiple-output (MU-MIMO) reception. Adding antenna elements provides more spatial degrees of freedom for signal separation, but in a fully digital array it also requires more radio-frequency chains and increases the baseband processing load, raising hardware cost and power consumption `[irshad2026wideband]`. Spatial filtering is one approach to jamming mitigation in wireless networks `[pirayesh2022survey]`. With a fixed number of antenna elements, the receiver can adapt its combining weights to suppress interference `[frost1972algorithm]`. Examples include jamming-resistant receivers for the massive MIMO uplink `[do2018jamming]` and direction-based jamming detection and suppression in millimeter-wave massive MIMO networks `[bagherinejad2021direction]`. However, if the desired signal and the interference have similar spatial responses at a fixed array, combining weights that attenuate the interference may also attenuate the desired signal.

Movable antennas (MAs) allow the receiver to adjust the array geometry to the propagation and interference conditions while keeping the number of elements fixed `[zhu2024opportunities, zhu2026tutorial]`. Each element can move within a limited region. Moving an element changes the phase of each propagation path at that element and hence the spatial responses of the desired signal and the interference `[zhu2024model, ning2025architectures]`. Related approaches include fluid antenna systems (FASs), which select among receive ports to exploit differences in fading across positions `[wong2021fluid, wong2022fama]`, and reconfigurable intelligent surfaces (RISs), which modify the propagation channel by adjusting the surface response `[irshad2026wideband]`. For an MA receiver, a geometry that makes the desired signal and the interference easier to distinguish allows the combiner to suppress interference more effectively. Selecting such a geometry requires comparing reception performance across candidate positions. In model-based designs, this comparison depends on the channel state information (CSI) available to the receiver.

### 1.1 Related Work

Under perfect CSI, antenna positioning has been studied for both narrowband and wideband MA systems. In the narrowband setting, Ma et al. characterized the MIMO channel capacity achievable by optimizing the antenna positions `[ma2024capacity]`. Joint design of antenna positions and beamforming weights has also been used to preserve array gain in a desired direction while placing nulls in undesired directions `[zhu2023null]`, and to form multiple beams `[ma2024multibeam]`. For multiuser uplink reception, Xiao et al. jointly optimized the BS antenna positions, receive combining weights, and user transmit powers to maximize the minimum achievable rate among users `[xiao2024uplink]`. In wideband systems, all subcarriers share the same antenna positions, so position optimization must account for the channel responses across subcarriers. Zhu et al. jointly optimized the transmit and receive antenna positions and the subcarrier power allocation to maximize the achievable rate over a frequency-selective channel `[zhu2024wideband]`. For a multiuser MISO-OFDM downlink, Zheng et al. jointly optimized the antenna positions shared by all subcarriers and the transmit beamformers on individual subcarriers to maximize the average rate `[zheng2026ofdm]`.

When the CSI required for antenna positioning is imperfect, existing studies have taken two main approaches. The first is to estimate the channel and use the estimate to select antenna positions. In MA systems, measurements at a few positions can be used to estimate multipath parameters and reconstruct the channel at other candidate positions `[ma2023cs, xiao2024cs]`. In wideband systems, this reconstruction also covers the frequency response across subcarriers `[xiao2026widebandcs]`. For example, Dong et al. used the reconstructed channel response across frequencies and positions to select receive ports in a wideband FAS, with the aim of maximizing the channel gain of the weakest subcarrier `[dong2026wbfasspatial]`. The second approach is to account explicitly for CSI uncertainty when optimizing antenna positions. For fixed arrays, classical robust beamforming studies have addressed uncertainty in the desired array response `[vorobyov2003robust, li2003capon, lorenz2005robust]`. For MA systems, Ma et al. considered both norm-bounded and random CSI errors in antenna position optimization for a MISO system `[ma2025robust]`, and Ni et al. incorporated angular uncertainty into resource allocation for a multiuser downlink `[ni2026angular]`. Studies on jamming suppression with receive MAs have explored learning-based mitigation and joint optimization of antenna positions and receive beamforming `[tang2025jamming, chen2026unified]`.

Two studies more closely related to our work considered jamming suppression at MA receivers under imperfect jamming information. Su et al. used a neural network to select antenna positions from imperfect estimates of the jamming directions of arrival (DOAs) and applied zero-forcing combining at the selected positions `[su2026jamming]`. Chen et al. considered unknown jamming channels and used the sample covariance of the signals received at the current antenna positions to update the positions and compute the minimum variance distortionless response (MVDR) combining weights `[chen2026ptrso]`. Both studies used narrowband array models. For a wideband receiver, it remains unclear how to select a common array geometry that supports effective jamming suppression across frequencies when the DOAs of the jamming paths are uncertain.

### 1.2 Motivations and Contributions

In wideband reception, signals arriving along different paths from the same jammer add coherently at the array. Differences in path delays make their relative phases vary with frequency. Errors in the path DOAs also affect the spatial phase predicted for each path when an antenna moves. A geometry that yields a low residual interference level at one frequency under the estimated DOAs may therefore provide weaker suppression at the actual DOAs or at another frequency. Although the receiver can adjust the combining weights separately at each frequency, all frequencies share the same physical array. Moving an element to improve suppression at one frequency may thus make reception at another frequency more sensitive to DOA errors. We consider bounded errors in the jamming-path DOAs and jointly design the antenna positions and per-frequency receive combiners to maximize the worst-case output signal-to-interference-plus-noise ratio (SINR) over the sampled frequencies and admissible combinations of path DOAs. The main contributions of this work are as follows:

- **Problem Formulation:** We formulate a robust wideband MA reception problem for a single jammer with multiple coherent propagation paths. At each frequency, the jamming channel retains both the phase differences due to path delays and the spatial phase of each path, which depends on its DOA and the antenna positions. With unit gain on the desired channel and the same desired-signal power at all frequencies, maximizing the worst-case output SINR is equivalent to minimizing the worst-case output interference-plus-noise power. For a given array geometry, the robust combining problems can then be solved independently across frequencies. The largest of their optimal values determines the full-band cost of that geometry.
- **CAFO Algorithm:** We develop CAFO, an antenna position optimization algorithm that uses per-frequency primal and dual bounds. As the antennas move, the frequency that determines the full-band cost can change. Solving the robust combining problem to high accuracy at every frequency for each trial geometry is therefore costly. For a finite set of DOA design scenarios, we construct an upper bound from a feasible combiner and a lower bound from a dual feasible solution at each frequency. If the upper bound at one frequency is below the lower bound at another, the former cannot determine the full-band cost at that geometry. CAFO uses this condition to select the frequencies that require accurate inner solves. We also derive a sufficient condition for accepting a position update by comparing the full-band upper bound at the trial geometry with the full-band lower bound at the current geometry. When this condition holds, the update reduces the full-band cost even if the inner combining problems are solved inexactly.
- **Performance Evaluation:** We conduct extensive simulations to evaluate the proposed MA-aided robust wideband reception scheme. The results show that optimizing the antenna positions improves worst-case reception performance across the band compared with a fixed array. For a representative bandwidth, full-band position optimization improves the mean worst-case output SINR by approximately 3.7 dB over center-frequency position optimization. When the jamming-path DOAs are imperfectly estimated, explicitly accounting for DOA uncertainty mitigates the performance loss associated with using only the nominal DOAs. Compared with all-frequency SQP, CAFO reduces the median design time by approximately 64.5%, with only a 0.04 dB difference in median worst-case output SINR. Overall, the proposed scheme improves reception reliability in wideband environments with uncertain jamming DOAs while reducing the computational effort and time required for receiver design.

> [!note] Notation
> Boldface lowercase and uppercase letters denote vectors and matrices, respectively. The superscripts $(\cdot)^{\mathsf{T}}$ and $(\cdot)^{\mathrm{H}}$ represent transpose and conjugate transpose, respectively. The symbols $\|\cdot\|_2$, $\mathbb{R}$, and $\mathbb{C}$ denote the Euclidean norm, the set of real numbers, and the set of complex numbers, respectively.

---

## 2. System Model

This section introduces the considered wideband MA-aided anti-jamming reception system, as illustrated in Fig. 1. The frequency-selective multipath channel model, jammer DOA uncertainty, and worst-case reception performance metric are then presented.

### 2.1 Wideband Receiver With Movable Antennas

In this paper, we consider a movable-antenna (MA)-enabled wideband anti-jamming reception system, as illustrated in Fig. 1. The system consists of one desired transmitter, one jammer, and a receiver equipped with $M$ MAs. The desired transmitter sends a single data stream, while the jammer emits an interference signal. Both signals undergo multipath propagation before arriving at the receiver, where surrounding buildings and vehicles are illustrated as representative scattering objects.

Since the jammer and the receiver are noncooperative, the receiver cannot directly obtain the jammer's exact directional information. Although the directions of arrival (DOAs) of the jamming paths can be estimated from received observations, estimation inaccuracies may lead to deviations from their actual directions. Accordingly, we assume that the DOA of each jamming path lies within a bounded uncertainty region around its estimate.

To mitigate the resulting interference, the receive MAs can be independently repositioned within a two-dimensional region. The receiver adopts a fully digital architecture. Once the MA geometry is determined, it remains fixed during the considered reception interval and is shared across the entire operating band. Frequency-dependent digital combining is employed.

> *Figure 1: System model of the considered wideband MA-aided anti-jamming system under jammer DOA uncertainty (`0.pdf`).*

Let $\mathbf{p}_m = [x_m, y_m]^{\mathsf{T}} \in \mathbb{R}^2$ be the position of MA $m$, and let $\mathbf{P} = [\mathbf{p}_1, \ldots, \mathbf{p}_M]^{\mathsf{T}} \in \mathbb{R}^{M \times 2}$ collect the antenna coordinates. The feasible position set is
$$
\mathcal{P} = \big\{ \mathbf{P} : \mathbf{p}_m \in \mathcal{R}, \ \forall m, \quad \|\mathbf{p}_m - \mathbf{p}_n\|_2 \ge d_{\min}, \ \forall m < n \big\}, \tag{1}
$$
where $\mathcal{R} = [-A/2, A/2] \times [-A/2, A/2]$ is a square movement region with side length $A$ and $d_{\min}$ is the minimum inter-element spacing.

Let $f_c$ and $B$ denote the center frequency and operating bandwidth, respectively. The wideband channel is characterized over the continuous frequency interval $[f_c - B/2, f_c + B/2]$. For numerical evaluation, we consider $K$ uniformly spaced frequency samples, given by
$$
f_k = f_c - \frac{B}{2} + \frac{(k-1)B}{K-1}, \quad k = 1, \ldots, K. \tag{2}
$$

Under a far-field plane-wave model, the steering vector is
$$
\mathbf{a}(f, \theta; \mathbf{P}) = \left[ \exp\left( \mathrm{j} \frac{2\pi f}{c} \mathbf{p}_m^{\mathsf{T}} \mathbf{u}(\theta) \right) \right]_{m=1}^{M}, \tag{3}
$$
where $c$ is the propagation speed and $\mathbf{u}(\theta) = [\cos\theta, \sin\theta]^{\mathsf{T}}$. We consider azimuthal DOA uncertainty, with the elevation angles assumed to be fixed.

### 2.2 Frequency-Selective Multipath Channels

Both the desired signal and the jammer experience coherent multipath propagation. For $q \in \{s, j\}$, let $L_q$ denote the number of paths, and let $\alpha_{q,\ell}$, $\tau_{q,\ell}$, and $\theta_{q,\ell}$ be the complex gain, propagation delay, and azimuth of path $\ell$, respectively. At frequency $f_k$, the corresponding channel vector is
$$
\mathbf{h}_{q,k}(\mathbf{P}) = \sum_{\ell=1}^{L_q} \alpha_{q,\ell} \exp\left[ -\mathrm{j} 2\pi (f_k - f_c) \tau_{q,\ell} \right] \mathbf{a}(f_k, \theta_{q,\ell}; \mathbf{P}). \tag{4}
$$
The phase at the center frequency associated with each propagation delay is absorbed into $\alpha_{q,\ell}$.

The desired-signal CSI is assumed known, whereas the DOAs of the jammer's multipath components are imperfectly estimated. Specifically, the actual DOA of the $\ell$-th jamming path is modeled as
$$
\theta_{j,\ell} = \widehat{\theta}_{j,\ell} + \delta_\ell, \qquad |\delta_\ell| \le \Delta, \quad \ell = 1, \ldots, L_j, \tag{5}
$$
where $\widehat{\theta}_{j,\ell}$ and $\delta_\ell$ denote the nominal DOA and its estimation error, respectively. The remaining jammer channel parameters are assumed known to isolate the impact of DOA estimation errors. Defining the joint DOA error vector as $\boldsymbol{\delta} = [\delta_1, \ldots, \delta_{L_j}]^{\mathsf{T}}$, the uncertainty set is given by
$$
\mathcal{U}(\Delta) = \left\{ \boldsymbol{\delta} \in \mathbb{R}^{L_j} : |\delta_\ell| \le \Delta, \ \forall \ell \right\}. \tag{6}
$$
The DOA error of each jamming path is shared across all frequency samples.

### 2.3 Received Signal and Worst-Case SINR

At the $k$-th sampled frequency, the received vector is modeled as
$$
\mathbf{y}_k = \sqrt{P_s}\,\mathbf{h}_{s,k}(\mathbf{P}) s_k + \sqrt{P_j}\,\mathbf{h}_{j,k}(\mathbf{P}, \boldsymbol{\delta}) j_k + \mathbf{n}_k. \tag{7}
$$
Here, $P_s$ and $P_j$ denote the desired-signal and jammer powers, respectively. The source signals $s_k$ and $j_k$ are assumed to be uncorrelated with unit power, and the additive noise follows $\mathbf{n}_k \sim \mathcal{CN}(\mathbf{0}, \sigma^2 \mathbf{I}_M)$.

Let $\mathbf{w}_k \in \mathbb{C}^M$ be the receive combining vector at frequency $f_k$. The output $z_k = \mathbf{w}_k^{\mathrm{H}} \mathbf{y}_k$ has SINR
$$
\gamma_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}) = \frac{P_s \big| \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) \big|^2}{P_j \big| \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{j,k}(\mathbf{P}, \boldsymbol{\delta}) \big|^2 + \sigma^2 \|\mathbf{w}_k\|_2^2}. \tag{8}
$$
We impose the distortionless-response normalization
$$
\mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1, \quad k = 1, \ldots, K, \tag{9}
$$
so that the desired-signal output power is $P_s$. The sampled-band worst-case SINR is then defined as
$$
\gamma_{\mathrm{wc}}\big(\mathbf{P}, \{\mathbf{w}_k\}\big) = \min_{\substack{1 \le k \le K \\ \boldsymbol{\delta} \in \mathcal{U}(\Delta)}} \gamma_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}). \tag{10}
$$

The next section formulates the joint optimization of the common MA geometry $\mathbf{P}$ and the frequency-dependent combining vectors $\{\mathbf{w}_k\}_{k=1}^{K}$.

---

## 3. Robust Wideband MA Design

### 3.1 Problem Formulation and Challenges

Based on the system model in Section 2, we jointly optimize the common MA positions and frequency-dependent receive combining vectors to maximize the worst-case SINR over the operating band and the bounded jammer DOA uncertainty set. The resulting problem is formulated as
$$
\begin{aligned}
\max_{\mathbf{P}, \{\mathbf{w}_k\}} \quad & \min_{\substack{1 \le k \le K \\ \boldsymbol{\delta} \in \mathcal{U}(\Delta)}} \gamma_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}) \\
\mathrm{s.t.} \quad & \mathbf{P} \in \mathcal{P}, \\
& \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1, \quad \forall k.
\end{aligned} \tag{11}
$$
Here, all frequency samples share the same MA geometry $\mathbf{P}$, whereas each frequency sample employs an independently designed combining vector $\mathbf{w}_k$.

Under the distortionless response constraint, the desired-signal output power is fixed at $P_s$. Define the interference-plus-noise covariance matrix and the corresponding output power as
$$
\begin{aligned}
\mathbf{R}_k(\mathbf{P}, \boldsymbol{\delta}) &= P_j \mathbf{h}_{j,k}(\mathbf{P}, \boldsymbol{\delta}) \mathbf{h}_{j,k}^{\mathrm{H}}(\mathbf{P}, \boldsymbol{\delta}) + \sigma^2 \mathbf{I}, \\
J_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}) &= \mathbf{w}_k^{\mathrm{H}} \mathbf{R}_k(\mathbf{P}, \boldsymbol{\delta}) \mathbf{w}_k.
\end{aligned} \tag{12}
$$
Accordingly, the SINR can be expressed as $\gamma_k = P_s / J_k$. Since $P_s$ is constant and $J_k > 0$, maximizing the worst-case SINR is equivalent to minimizing the maximum interference-plus-noise output power. Problem (11) can therefore be equivalently rewritten as
$$
\begin{aligned}
\min_{\mathbf{P}, \{\mathbf{w}_k\}} \quad & \max_{\substack{1 \le k \le K \\ \boldsymbol{\delta} \in \mathcal{U}(\Delta)}} J_k(\mathbf{P}, \mathbf{w}_k, \boldsymbol{\delta}) \\
\mathrm{s.t.} \quad & \mathbf{P} \in \mathcal{P}, \\
& \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1, \quad \forall k.
\end{aligned} \tag{13}
$$

Despite the equivalent reformulation, the resulting problem remains challenging. First, the continuous joint DOA uncertainty requires worst-case interference evaluation. Second, the common MA geometry affects the frequency-dependent desired and jamming channels, leading to competing position sensitivities across the operating band. Third, the minimum inter-element spacing constraints introduce nonconvexity, while changes in the worst-case frequency and DOA realization may lead to a nonsmooth objective.

Moreover, each MA position update generally requires repeated robust combining optimization across all frequency samples, resulting in substantial computational overhead during iterative position optimization. These challenges motivate a structural reformulation that exploits frequency-wise separability and the dual structure of robust combining.

### 3.2 Structural Problem Reformulation

To make the continuous DOA uncertainty tractable, we introduce a finite set of joint DOA-error scenarios $\mathcal{D} = \{\boldsymbol{\delta}^{(i)}\}_{i=1}^{N_d} \subset \mathcal{U}(\Delta)$. Each scenario specifies the DOA errors of all jamming paths and is shared across frequency samples. Defining $\mathbf{R}_{k,i}(\mathbf{P}) = \mathbf{R}_k(\mathbf{P}, \boldsymbol{\delta}^{(i)})$ and $J_{k,i}(\mathbf{P}, \mathbf{w}_k) = \mathbf{w}_k^{\mathrm{H}} \mathbf{R}_{k,i}(\mathbf{P}) \mathbf{w}_k$, we obtain the finite-scenario approximation of (13):
$$
\begin{aligned}
\min_{\mathbf{P}, \{\mathbf{w}_k\}} \quad & \max_{\substack{1 \le k \le K \\ 1 \le i \le N_d}} J_{k,i}(\mathbf{P}, \mathbf{w}_k) \\
\mathrm{s.t.} \quad & \mathbf{P} \in \mathcal{P}, \\
& \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1, \quad \forall k.
\end{aligned} \tag{14}
$$
The scenario discretization approximates the continuous uncertainty set; the subsequent reformulations are exact for the resulting finite-scenario problem.

Although all frequencies share the same MA positions, their combining constraints are independent for a fixed $\mathbf{P}$. Let $\mathcal{W}_k(\mathbf{P}) = \{ \mathbf{w}_k : \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1 \}$ and define the optimal robust output power at frequency $f_k$ as
$$
v_k(\mathbf{P}) = \min_{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})} \max_{1 \le i \le N_d} J_{k,i}(\mathbf{P}, \mathbf{w}_k). \tag{15}
$$
The independence of the combining variables across frequency samples yields
$$
\min_{\{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})\}} \max_{k,i} J_{k,i}(\mathbf{P}, \mathbf{w}_k) = \max_{1 \le k \le K} v_k(\mathbf{P}). \tag{16}
$$
The proof is provided in Appendix A. Thus, the combining vectors can be optimized separately across frequencies for any fixed MA geometry.

It remains to evaluate $v_k(\mathbf{P})$, which involves competing worst-case DOA scenarios. For a fixed $\mathbf{P}$, the single-frequency problem admits the convex epigraph formulation
$$
\begin{aligned}
\min_{\mathbf{w}_k, t_k} \quad & t_k \\
\mathrm{s.t.} \quad & \mathbf{w}_k^{\mathrm{H}} \mathbf{R}_{k,i}(\mathbf{P}) \mathbf{w}_k \le t_k, \quad \forall i, \\
& \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1.
\end{aligned} \tag{17}
$$
Since $\mathbf{R}_{k,i}(\mathbf{P}) \succ \mathbf{0}$ and Slater's condition holds whenever $\mathbf{h}_{s,k}(\mathbf{P}) \neq \mathbf{0}$, strong duality applies.

Introducing the scenario multipliers $\mathbf{q}_k$ gives
$$
\begin{aligned}
\mathcal{Q} &= \left\{ \mathbf{q}_k \in \mathbb{R}_+^{N_d} : \sum_{i=1}^{N_d} q_{k,i} = 1 \right\}, \\
\mathbf{R}_k(\mathbf{P}, \mathbf{q}_k) &= \sum_{i=1}^{N_d} q_{k,i} \mathbf{R}_{k,i}(\mathbf{P}).
\end{aligned} \tag{18}
$$
For any $\mathbf{q}_k \in \mathcal{Q}$, the corresponding weighted combining problem has the MVDR solution
$$
\mathbf{w}_k(\mathbf{P}, \mathbf{q}_k) = \frac{\mathbf{R}_k^{-1} \mathbf{h}_{s,k}}{\mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k}}, \tag{19}
$$
where the arguments of $\mathbf{R}_k$ and $\mathbf{h}_{s,k}$ are omitted for compactness. Its optimal value is
$$
\phi_k(\mathbf{P}, \mathbf{q}_k) = \frac{1}{\mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k}}. \tag{20}
$$
Consequently, strong duality gives
$$
v_k(\mathbf{P}) = \max_{\mathbf{q}_k \in \mathcal{Q}} \phi_k(\mathbf{P}, \mathbf{q}_k). \tag{21}
$$
An optimal combining vector is recovered by substituting an optimal dual solution $\mathbf{q}_k^\star$ into (19). The detailed proof, including the KKT optimality conditions, is given in Appendix B.

Combining the frequency-wise decomposition and the strong-duality reformulation, the finite-scenario problem reduces to
$$
\min_{\mathbf{P} \in \mathcal{P}} \ V(\mathbf{P}), \qquad V(\mathbf{P}) = \max_{1 \le k \le K} \max_{\mathbf{q}_k \in \mathcal{Q}} \phi_k(\mathbf{P}, \mathbf{q}_k). \tag{22}
$$

This reformulation eliminates the explicit combining variables while preserving their optimal robust response for each fixed MA geometry. Nevertheless, the resulting position optimization remains nonconvex and potentially nonsmooth due to the geometric constraints and the switching of worst-case frequencies and dual solutions. Moreover, repeated robust combining optimization across all frequency samples incurs substantial computational overhead during iterative position updates.

To address these challenges, we exploit the strong-duality-based reformulation of the robust combining subproblems to derive computable bounds on their optimal values. These bounds enable certified frequency screening and selective refinement without fully solving every inner subproblem. Building upon the primal–dual bounds, we develop a certified active-frequency optimization (CAFO) algorithm that adaptively identifies potential bottleneck frequencies and selectively refines the robust combining subproblems to reduce computational overhead during wideband MA position optimization.

### 3.3 Proposed Certified Active-Frequency Optimization Algorithm

The main challenge in wideband MA reception arises from the shared antenna geometry and the worst-frequency performance criterion. A position update affects the robust reception performance across all frequencies and may shift the full-band bottleneck. Position optimization must therefore improve the current bottleneck while identifying newly emerging ones.

Conventional all-frequency SQP evaluates each trial geometry by solving the robust combining problems at all frequencies. This approach accounts for cross-frequency bottleneck migration but requires repeated inner optimizations during line search. However, only a subset of frequencies may determine the current worst-case objective. Reducing unnecessary inner solves without overlooking potential bottlenecks is therefore essential for computational efficiency.

The accuracy of these inner solutions also affects outer position updates. Conventional SQP evaluates trial geometries using numerical inner solutions and applies the Armijo line-search criterion. Inexact inner optimization may overestimate the trial objective. The analysis in Appendix C shows that the numerical Armijo condition depends on the difference between inner optimization errors at the current and trial geometries. A larger error at the trial geometry makes the acceptance condition more restrictive and may cause conservative rejection of a trial satisfying the exact sufficient-decrease condition. Thus, inner optimization affects both the computational cost and the reliability of outer position updates.

To address these challenges, we propose a certified active-frequency optimization (CAFO) algorithm. It incorporates two complementary mechanisms:
1. **Efficient frequency screening:** Uses primal–dual bounds to exclude non-bottleneck frequencies and dynamically update the potential bottleneck set after position changes, reducing unnecessary inner optimizations.
2. **Reliable position updates:** Uses feasible receive combiners and primal–dual certificates to assess trial acceptance and mitigate conservative rejection caused by inexact inner solutions.

#### 3.3.1 Efficient Frequency Screening

Let $\mathbf{x} = \operatorname{vec}(\mathbf{P}) / \lambda_c \in \mathbb{R}^{2M}$, where $\lambda_c = c / f_c$. For each frequency, consider a dual-feasible vector $\bar{\mathbf{q}}_k \in \mathcal{Q}$ and a distortionless combiner $\bar{\mathbf{w}}_k \in \mathcal{W}_k(\mathbf{x})$. Define
$$
\begin{aligned}
L_k(\mathbf{x}) &\triangleq \phi_k(\mathbf{x}, \bar{\mathbf{q}}_k) \le v_k(\mathbf{x}), \\
U_k(\mathbf{x}) &\triangleq \max_{1 \le i \le N_d} \bar{\mathbf{w}}_k^{\mathrm{H}} \mathbf{R}_{k,i}(\mathbf{x}) \bar{\mathbf{w}}_k \ge v_k(\mathbf{x}).
\end{aligned} \tag{23}
$$
These bounds require only feasible primal and dual variables. A cached dual vector remains feasible after an MA position update because $\mathcal{Q}$ is geometry-independent; a cached combiner can be normalized to meet the new distortionless constraint. Thus, bounds can be updated without fully resolving every inner problem.

Set $L(\mathbf{x}) = \max_k L_k(\mathbf{x})$ and $U(\mathbf{x}) = \max_k U_k(\mathbf{x})$. Since $L(\mathbf{x}) \le V(\mathbf{x}) \le U(\mathbf{x})$,
$$
U_k(\mathbf{x}) < L(\mathbf{x}) \quad \Longrightarrow \quad k \notin \arg\max_j v_j(\mathbf{x}). \tag{24}
$$
According to Proposition 1, frequencies satisfying (24) can be safely excluded from the current worst-frequency set. The proof is provided in Appendix C.

We maintain the working frequency set
$$
\mathcal{A}_t = \left\{ k : U_k(\mathbf{x}^{(t)}) \ge L(\mathbf{x}^{(t)}) - \epsilon_t \right\}, \quad \epsilon_t \ge 0. \tag{25}
$$
It contains all current worst frequencies and retains additional near-bottleneck candidates. Inner solutions are selectively refined when tighter bounds or position sensitivities are needed.

#### 3.3.2 Reliable Position Updates

Let $\mathbf{x}_m$ denote the normalized position of antenna $m$, with coordinates $x_{m,d} = p_{m,d} / \lambda_c$, and let $\mathbf{x}$ stack the $M$ normalized positions. The steering coefficient $a_m(f_k, \theta; \mathbf{x})$ is evaluated at the physical position $\lambda_c \mathbf{x}_m$.

For a fixed feasible dual vector $\mathbf{q}_k$, the function $\phi_k(\mathbf{x}, \mathbf{q}_k)$ is differentiable when $\mathbf{h}_{s,k}(\mathbf{x}) \neq \mathbf{0}$. Its derivative with respect to coordinate $x_r$ is
$$
\frac{\partial \phi_k}{\partial x_r} = \mathbf{w}_k^{\mathrm{H}} \frac{\partial \mathbf{R}_k}{\partial x_r} \mathbf{w}_k - 2 \phi_k \operatorname{Re}\left\{ \mathbf{w}_k^{\mathrm{H}} \frac{\partial \mathbf{h}_{s,k}}{\partial x_r} \right\}, \tag{26}
$$
where $\mathbf{w}_k$ is the MVDR solution in (19) for the same $\mathbf{q}_k$. The steering derivative is
$$
\frac{\partial a_m(f_k, \theta; \mathbf{x})}{\partial x_{m,d}} = \mathrm{j} 2\pi \frac{f_k}{f_c} u_d(\theta) a_m(f_k, \theta; \mathbf{x}). \tag{27}
$$
The channel and covariance derivatives follow by the chain rule.

At the current accepted position $\mathbf{x}^{(t)}$, let $\widehat{\mathbf{q}}_{k,t}$ be a refined dual-feasible vector for $k \in \mathcal{A}_t$. Define $\ell_{k,t} = \phi_k(\mathbf{x}^{(t)}, \widehat{\mathbf{q}}_{k,t})$ and $\mathbf{g}_{k,t} = \nabla_{\mathbf{x}} \phi_k(\mathbf{x}^{(t)}, \widehat{\mathbf{q}}_{k,t})$. These quantities define local first-order models with the dual vectors held fixed. The search direction $\mathbf{d}_t$ is obtained by solving
$$
\begin{aligned}
\min_{\mathbf{d}, \eta} \quad & \eta + \frac{\mu_t}{2} \|\mathbf{d}\|_2^2 \\
\mathrm{s.t.} \quad & \ell_{k,t} + \mathbf{g}_{k,t}^{\mathsf{T}} \mathbf{d} \le \eta, \quad k \in \mathcal{A}_t, \\
& \mathbf{x}^{(t)} + \mathbf{d} \in \mathcal{X}_{\mathrm{box}}, \\
& \|\mathbf{d}\|_\infty \le \rho_t, \\
& 2 (\mathbf{r}_{mn}^{(t)})^{\mathsf{T}} (\mathbf{d}_m - \mathbf{d}_n) \ge \bar{d}_{\min}^2 - \|\mathbf{r}_{mn}^{(t)}\|_2^2, \quad m < n,
\end{aligned} \tag{28}
$$
where $\mathbf{r}_{mn}^{(t)} = \mathbf{x}_m^{(t)} - \mathbf{x}_n^{(t)}$, $\bar{d}_{\min} = d_{\min} / \lambda_c$, and $\mathcal{X}_{\mathrm{box}} = [-A/(2\lambda_c), A/(2\lambda_c)]^{2M}$. The linearized spacing constraints give an inner approximation of the feasible set. Starting from a feasible position, the scaled step $\alpha \mathbf{d}_t$ preserves the box and spacing constraints for $0 \le \alpha \le 1$.

Define the local model $m_t(\mathbf{d}) = \max_{k \in \mathcal{A}_t} \{\ell_{k,t} + \mathbf{g}_{k,t}^{\mathsf{T}} \mathbf{d}\}$ and the predicted reduction $\Delta_t = m_t(\mathbf{0}) - m_t(\mathbf{d}_t)$. For $\Delta_t > 0$, CAFO evaluates the trial position $\mathbf{x}^{+} = \mathbf{x}^{(t)} + \alpha \mathbf{d}_t$ and evaluates bounds at all $K$ frequencies. The working set $\mathcal{A}_t$ and direction $\mathbf{d}_t$ stay fixed during backtracking. A frequency outside $\mathcal{A}_t$ can therefore influence acceptance through its trial bounds. The working set is formed anew at the start of the next outer iteration.

In all-frequency SQP, the numerical Armijo comparison depends on the difference between the inner-solver errors at the current and trial positions, as shown in Appendix C.3. For a given numerical acceptance threshold, an inexact trial evaluation can exceed that threshold even when another feasible combiner bank yields an upper bound below it.

CAFO instead uses a lower bound at the current position and an upper bound at the trial position. Specifically, define $L_t = L(\mathbf{x}^{(t)})$, $U_+ = U(\mathbf{x}^{+})$, and $L_+ = L(\mathbf{x}^{+})$, where $L$ and $U$ are the full-band objective bounds. The sufficient-decrease test is
$$
U_+ \le T_t(\alpha), \qquad T_t(\alpha) = L_t - c_a \alpha \Delta_t, \qquad 0 < c_a < 1. \tag{29}
$$
Writing $V_t = V(\mathbf{x}^{(t)})$ and $V_+ = V(\mathbf{x}^{+})$, the test is equivalent to
$$
V_t - V_+ \ge c_a \alpha \Delta_t + \underbrace{(V_t - L_t)}_{\text{current lower-bound gap}} + \underbrace{(U_+ - V_+)}_{\text{trial upper-bound gap}}. \tag{30}
$$
Both gaps are nonnegative, so an accepted step decreases the objective by at least $c_a \alpha \Delta_t$. The two gaps determine how much additional decrease is needed for certification. Refining the feasible trial combiners can reduce the trial upper-bound gap by lowering $U_+$.

If $L_+ > T_t(\alpha)$, the trial fails the bound test. If $L_+ \le T_t(\alpha) < U_+$, CAFO refines only the frequencies whose bounds leave the test undecided. Upon acceptance, it retains the feasible combiners that produced $U_+$ as the primal cache for the next iteration. Proposition 2 in Appendix C establishes the sufficient-decrease guarantee and feasible combiner recovery. Algorithm 1 summarizes the procedure.

> [!info] Algorithm 1: Certified Active-Frequency Optimization (CAFO)
> **Require:** Feasible initial geometries, design scenarios $\mathcal{D}$, tolerances, and trust-region parameters.
> **Ensure:** Selected geometry $\mathbf{x}^{\star}$ and feasible combiners $\{\mathbf{w}_k^{\star}\}_{k=1}^{K}$.
>
> 1. $U_{\mathrm{best}} \gets +\infty$.
> 2. **For** each initial geometry $\mathbf{x}^{(0)}$:
>    1. Initialize the trust region and primal–dual caches.
>    2. **For** $t = 0, \ldots, T-1$:
>       3. Update all bounds at $\mathbf{x}^{(t)}$ and form $\mathcal{A}_t$ by (25).
>       4. Refine the inner solutions and build the local models for $k \in \mathcal{A}_t$ at $\mathbf{x}^{(t)}$.
>       5. $L_t \gets \max_k L_k(\mathbf{x}^{(t)})$.
>       6. Solve (28) for $\mathbf{d}_t$.
>       7. Set $\mathrm{accepted} \gets \mathrm{false}$ and $\alpha \gets 0$.
>       8. **If** the QP succeeds:
>          - $\Delta_t \gets m_t(\mathbf{0}) - m_t(\mathbf{d}_t)$.
>          - **If** $\Delta_t > 0$ **then** $\alpha \gets 1$.
>       9. **While** $\alpha > 0$ and $\alpha \ge \alpha_{\min}$:
>          - $\mathbf{x}^{+} \gets \mathbf{x}^{(t)} + \alpha \mathbf{d}_t$.
>          - **If** $\mathbf{x}^{+}$ is infeasible **then** halve $\alpha$ and **continue**.
>          - Evaluate $L_{k,+}$, $U_{k,+}$ and cache feasible trial combiners for all $k$.
>          - $L_+ \gets \max_k L_{k,+}$, $U_+ \gets \max_k U_{k,+}$.
>          - $T_t(\alpha) \gets L_t - c_a \alpha \Delta_t$.
>          - While $L_+ \le T_t(\alpha) < U_+$ and budget remains, refine frequencies with $U_{k,+} > T_t(\alpha)$ and update bounds and trial caches.
>          - **If** $U_+ \le T_t(\alpha)$:
>            - Accept $\mathbf{x}^{(t+1)} \gets \mathbf{x}^{+}$ and the trial caches.
>            - Set $\mathrm{accepted} \gets \mathrm{true}$ and **break**.
>          - $\alpha \gets \alpha / 2$.
>       10. **If** $\mathrm{accepted} = \mathrm{false}$:
>          - Keep $\mathbf{x}^{(t+1)} = \mathbf{x}^{(t)}$ and its caches, and shrink the trust region.
>    11. Evaluate the worst-case output power $U_{\mathrm{end}}$ of the final combiner bank over all frequencies and scenarios in $\mathcal{D}$.
>    12. **If** $U_{\mathrm{end}} < U_{\mathrm{best}}$:
>       - Set $U_{\mathrm{best}} \gets U_{\mathrm{end}}$ and retain $\mathbf{x}^{(T)}$ and its combiners as $\mathbf{x}^{\star}$ and $\{\mathbf{w}_k^\star\}$.

---

## 4. Numerical Results

We evaluate how the choice of antenna positions affects the worst-case output SINR across the band as the bandwidth, jamming power, and DOA uncertainty vary. We then compare CAFO with the all-frequency SQP benchmark in terms of reception performance and design time, and examine the computational savings from frequency screening and bound-based position updates.

### 4.1 Simulation Setup

We consider a single-user uplink in which one desired transmitter and one jammer communicate through multipath channels to a receiver equipped with $M = 4$ movable antennas. The receive antennas can move within a common square region of side length $A = 0.28\text{ m}$ ($A/\lambda_c \approx 1.54$), where $\lambda_c = c/f_c$ is the wavelength at $f_c = 1.65\text{ GHz}$. The minimum inter-antenna spacing is $d_{\min} = \lambda_c / 2$. For an operating bandwidth $B > 0$, we evaluate the receiver at $K = 64$ uniformly spaced frequencies from $f_c - B/2$ to $f_c + B/2$, including both band edges. All frequencies share the same antenna positions, while each frequency has its own receive combiner.

The desired signal and the jamming signal each arrive over three paths. The path contributions from each source are added coherently at each antenna and frequency. The receiver knows the desired channel and the gains and delays of the jamming paths. Each jamming-path DOA has a bounded estimation error with half-width $\Delta = 5^\circ$. A DOA error scenario specifies one angular offset per jamming path, and the same offsets apply across the band. The jamming-path delays span $50\text{ ns}$. We set the desired source power to $P_s = 1$ and the noise variance at each receive antenna to $\sigma^2 = 0.4$. The bandwidth sweep and the ablation study use $P_j = 100$, corresponding to a source J/S of $10\log_{10}(P_j/P_s) = 20\text{ dB}$.

For the bandwidth sweep and the ablation study, we use $100$ channel realizations. The nominal path angles and delays are fixed across realizations, while the phases of the nondominant path gains are drawn independently for each realization. The robust design uses $48$ joint DOA error scenarios. We evaluate each design on a separate audit set that includes independently drawn angular offsets and all joint angular corners. For each realization, we first take the minimum output SINR over the sampled frequencies and audit scenarios. We then average these per-realization values in dB to obtain the mean joint worst-case SINR. The empirical reception success rate is the fraction of tested realizations for which the joint worst-case SINR is at least $0\text{ dB}$.

### 4.2 Effect of Full-Band Antenna Position Optimization

> *Figure 2: Wideband reception performance (`Figures/fig_4_fullband_sinr_and_bandwidth.pdf`). (a) Per-frequency worst-case SINR over a $300$-MHz band for a representative channel realization. (b) Mean joint worst-case SINR versus operating bandwidth with a fixed jamming path delay span of $50\text{ ns}$.*

Fig. 2(a) shows the worst-case SINR over the audit DOA scenarios at each of the 64 frequency points. The minimum SINR across these frequencies determines the joint worst-case SINR for the considered channel realization. Although Center-MA-Robust achieves an SINR of nearly $8\text{ dB}$ at $1.615\text{ GHz}$, its SINR drops to approximately $-0.5\text{ dB}$ at $1.529\text{ GHz}$. In contrast, Full-Frequency Robust MA and CAFO achieve minimum SINRs of approximately $2.0$ and $1.9\text{ dB}$, respectively, yielding improvements of about $2.5$ and $2.4\text{ dB}$ over Center-MA-Robust. These results show that a higher SINR at individual frequencies does not necessarily lead to better worst-case reception performance over the entire band. Moreover, the worst-case frequency of Center-MA-Robust lies within the band rather than at its center or edges, highlighting the limitation of evaluating only a few predefined frequencies.

Fig. 2(b) shows the mean joint worst-case SINR versus operating bandwidth. At $B = 40\text{ MHz}$, Full-Frequency Robust MA achieves approximately $2.6\text{ dB}$, compared with $-1.1\text{ dB}$ for Center-MA-Robust. As the bandwidth increases to $300\text{ MHz}$, the corresponding SINRs decrease to approximately $2.0$ and $-2.0\text{ dB}$, respectively. The performance gap increases from $3.7$ to $4.0\text{ dB}$. This is because a larger bandwidth increases the variation in relative phases among jamming paths with different delays. Consequently, antenna positions optimized at the center frequency may not provide effective interference suppression at other frequencies. CAFO achieves performance close to that of Full-Frequency Robust MA across all tested bandwidths, demonstrating the effectiveness of frequency screening for wideband robust antenna position optimization.

### 4.3 Effect of Jamming Power

> *Figure 3: Effect of the source jamming-to-signal power ratio (J/S) on (a) the mean joint worst-case SINR and (b) the empirical reception success rate at a $0$-dB SINR threshold (`Figures/fig_5_jsr_sweep.pdf`).*

Fig. 3(a) shows the mean joint worst-case SINR versus source J/S. As the J/S increases, the SINR decreases for all schemes, while CAFO consistently achieves performance close to Full-Frequency Robust MA. At a J/S of $15\text{ dB}$, CAFO and Center-MA-Robust achieve SINRs of approximately $3.4$ and $1.4\text{ dB}$, respectively. At $20\text{ dB}$, the corresponding SINRs decrease to approximately $1.4$ and $-1.8\text{ dB}$, while Full-Frequency Robust MA achieves approximately $1.8\text{ dB}$. The $3.2$-dB SINR gain of CAFO over Center-MA-Robust demonstrates the benefit of full-band antenna position optimization under strong jamming.

Fig. 3(b) shows the reception success rate versus source J/S. At a J/S of $15\text{ dB}$, Center-MA-Robust, Full-Frequency Robust MA, and CAFO achieve a $100\%$ success rate. At $20\text{ dB}$, both full-band schemes maintain a $100\%$ success rate, whereas none of the other four schemes meets the $0$-dB SINR threshold in any tested channel realization. When the J/S increases to $25\text{ dB}$, the mean joint worst-case SINRs of both full-band schemes decrease to approximately $-2.4\text{ dB}$, resulting in zero reception success rates. Among the tested J/S values, both CAFO and Full-Frequency Robust MA maintain successful reception in all channel realizations up to $20\text{ dB}$, which is $5\text{ dB}$ higher than that of Center-MA-Robust.

### 4.4 Ablation Study and Computational Cost

> *Figure 4: Empirical cumulative distribution functions of (a) the audited joint worst-case SINR and (b) the design time per channel realization (`Figures/fig_6_cafo_ablation_cdf.pdf`). All-Frequency-SQP is the solver used for the Full-Frequency Robust MA benchmark.*

Fig. 4(a) compares the distributions of the joint worst-case SINR for the four methods over the tested channel realizations. The median SINRs of All-Frequency-SQP and CAFO are approximately $2.03$ and $1.99\text{ dB}$, respectively. The full-band reception performance is determined by the worst-case frequency. These results indicate that concentrating accurate inner solves on potential bottleneck frequencies can achieve reception performance close to the full-frequency baseline under the tested conditions. The difference between the two methods mainly lies in the SINR margin. For example, CAFO has a slightly higher proportion of channel realizations with a joint worst-case SINR below $1.5\text{ dB}$. Nevertheless, both methods meet the $0$-dB reception threshold in all tested channel realizations.

Fig. 4(b) shows the computational savings of the two mechanisms in antenna position optimization. Frequency screening reduces the number of frequencies that require accurate inner solves at each position update. This reduces the median design time from $8.3$ to $4.9\text{ s}$. The bound-based position update uses available bounds to determine whether a trial position satisfies the descent condition. This mechanism alone reduces the median design time to $4.2\text{ s}$. CAFO combines both mechanisms and further reduces the median design time to $2.9\text{ s}$. This result shows that frequency screening provides additional computational savings beyond those achieved by the bound-based position update alone. Compared with All-Frequency-SQP, CAFO reduces the median design time by approximately $65\%$. The corresponding loss in the median joint worst-case SINR is only $0.04\text{ dB}$.

---

## 5. Conclusion

This paper investigated wideband reception with MAs under bounded estimation errors in the DOAs of the jamming paths. We used a wideband multipath channel model that accounts for path delays and spatial phases. The model captures how the jamming channel response varies with frequency, receive antenna positions, and path DOAs. Based on this model, we developed a method to jointly design the antenna positions shared across the band and the per-frequency receive combining weights. Simulation results show that, with robust combining, optimizing the positions of the MAs yields a higher mean worst-case output SINR than using a fixed array. Explicitly accounting for DOA uncertainty mitigates the performance degradation observed when the design relies solely on nominal DOAs. For a movable array, optimizing the antenna positions across the full band further improves the worst-case output SINR compared with center-frequency position optimization. The proposed CAFO algorithm reduces the number of combining subproblems that require high-accuracy solutions during the position search. It achieves a worst-case output SINR comparable to that of all-frequency sequential quadratic programming with a shorter design time. Future work could extend the proposed MA-aided wideband anti-jamming framework to satellite links and multiuser uplinks by investigating joint antenna positioning and receive combining in the presence of multiple interferers and uncertainty in the distribution of desired-signal DOAs.

---

## Appendices

### Appendix A: Proof of Frequency-Wise Decomposition

For any fixed feasible MA geometry $\mathbf{P}$, define
$$
G_k(\mathbf{w}_k; \mathbf{P}) = \max_{1 \le i \le N_d} J_{k,i}(\mathbf{P}, \mathbf{w}_k).
$$
According to (15),
$$
v_k(\mathbf{P}) = \min_{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})} G_k(\mathbf{w}_k; \mathbf{P}).
$$
For any feasible collection $\{\mathbf{w}_k\}_{k=1}^{K}$, we have $G_k(\mathbf{w}_k; \mathbf{P}) \ge v_k(\mathbf{P})$ for every $k$. Consequently,
$$
\min_{\{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})\}} \max_k G_k(\mathbf{w}_k; \mathbf{P}) \ge \max_k v_k(\mathbf{P}). \tag{A.1}
$$
Conversely, let $\mathbf{w}_k^\star \in \arg\min_{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})} G_k(\mathbf{w}_k; \mathbf{P})$ denote an optimal combining vector for frequency $f_k$. Such a minimizer exists since $\mathbf{h}_{s,k}(\mathbf{P}) \neq \mathbf{0}$ and the noise covariance is positive definite.

Since the combining constraints are independent across frequency samples, the joint feasible set satisfies $\mathcal{W}(\mathbf{P}) = \prod_{k=1}^{K} \mathcal{W}_k(\mathbf{P})$. Therefore, the collection $\{\mathbf{w}_k^\star\}_{k=1}^{K}$ is jointly feasible, yielding
$$
\min_{\{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})\}} \max_k G_k(\mathbf{w}_k; \mathbf{P}) \le \max_k G_k(\mathbf{w}_k^\star; \mathbf{P}) = \max_k v_k(\mathbf{P}). \tag{A.2}
$$
Combining (A.1) and (A.2) establishes (16). $\blacksquare$

### Appendix B: Proof of Strong Duality and KKT Conditions

For any fixed feasible MA geometry $\mathbf{P}$ and frequency $f_k$, consider the epigraph formulation in (17). Since $\mathbf{R}_{k,i}(\mathbf{P}) \succ \mathbf{0}$, the problem is convex. Moreover, for $\mathbf{h}_{s,k}(\mathbf{P}) \neq \mathbf{0}$, choosing $\mathbf{w}_{k,0} = \mathbf{h}_{s,k}(\mathbf{P}) / \|\mathbf{h}_{s,k}(\mathbf{P})\|_2^2$ and $t_{k,0} > \max_i J_{k,i}(\mathbf{P}, \mathbf{w}_{k,0})$ yields a strictly feasible point. Hence, Slater's condition holds.

For notational simplicity, the dependence on $\mathbf{P}$ is omitted in the following derivation. Introducing nonnegative multipliers $q_{k,i} \ge 0$ for the scenario constraints, and retaining the distortionless constraint in the feasible set, the Lagrangian is
$$
\mathcal{L}_k(\mathbf{w}_k, t_k, \mathbf{q}_k) = \left(1 - \sum_{i=1}^{N_d} q_{k,i}\right) t_k + \mathbf{w}_k^{\mathrm{H}} \left(\sum_{i=1}^{N_d} q_{k,i} \mathbf{R}_{k,i}\right) \mathbf{w}_k. \tag{B.1}
$$
Minimization over $t_k \in \mathbb{R}$ yields a finite dual function only if $\sum_i q_{k,i} = 1$. Together with $q_{k,i} \ge 0$, this gives the simplex $\mathcal{Q}$ in (18). Consequently, for any $\mathbf{q}_k \in \mathcal{Q}$, the dual function is
$$
\phi_k(\mathbf{P}, \mathbf{q}_k) = \min_{\mathbf{w}_k} \ \mathbf{w}_k^{\mathrm{H}} \mathbf{R}_k(\mathbf{P}, \mathbf{q}_k) \mathbf{w}_k \quad \mathrm{s.t.} \quad \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}) = 1. \tag{B.2}
$$
Since $\mathbf{R}_k(\mathbf{P}, \mathbf{q}_k) \succ \mathbf{0}$, the Cauchy–Schwarz inequality gives
$$
1 = \left| \mathbf{w}_k^{\mathrm{H}} \mathbf{h}_{s,k} \right|^2 \le \left( \mathbf{w}_k^{\mathrm{H}} \mathbf{R}_k \mathbf{w}_k \right) \left( \mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k} \right), \tag{B.3}
$$
where $\mathbf{R}_k = \mathbf{R}_k(\mathbf{P}, \mathbf{q}_k)$. Equality is attained by
$$
\mathbf{w}_k(\mathbf{P}, \mathbf{q}_k) = \frac{\mathbf{R}_k^{-1} \mathbf{h}_{s,k}}{\mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k}}. \tag{B.4}
$$
Therefore,
$$
\phi_k(\mathbf{P}, \mathbf{q}_k) = \frac{1}{\mathbf{h}_{s,k}^{\mathrm{H}} \mathbf{R}_k^{-1} \mathbf{h}_{s,k}}. \tag{B.5}
$$
By convexity and Slater's condition, strong duality holds:
$$
v_k(\mathbf{P}) = \min_{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})} \max_i J_{k,i}(\mathbf{P}, \mathbf{w}_k) = \max_{\mathbf{q}_k \in \mathcal{Q}} \phi_k(\mathbf{P}, \mathbf{q}_k), \tag{B.6}
$$
which establishes (21).

Finally, let $\mathbf{q}_k^\star$ and $\mathbf{w}_k^{\mathrm{p}}$ be optimal dual and primal solutions, respectively. By strong duality,
$$
v_k(\mathbf{P}) = \min_{\mathbf{w}_k \in \mathcal{W}_k(\mathbf{P})} \sum_i q_{k,i}^\star J_{k,i}(\mathbf{P}, \mathbf{w}_k) \le \sum_i q_{k,i}^\star J_{k,i}(\mathbf{P}, \mathbf{w}_k^{\mathrm{p}}) \le \max_i J_{k,i}(\mathbf{P}, \mathbf{w}_k^{\mathrm{p}}) = v_k(\mathbf{P}). \tag{B.7}
$$
Hence, all inequalities hold with equality. Since $\mathbf{R}_k(\mathbf{P}, \mathbf{q}_k^\star) \succ \mathbf{0}$, the weighted combining problem has a unique minimizer, yielding $\mathbf{w}_k^{\mathrm{p}} = \mathbf{w}_k(\mathbf{P}, \mathbf{q}_k^\star) \triangleq \mathbf{w}_k^\star$. Moreover, equality in (B.7), together with primal and dual feasibility, implies $q_{k,i}^\star \left[ J_{k,i}(\mathbf{P}, \mathbf{w}_k^\star) - v_k(\mathbf{P}) \right] = 0, \ \forall i$. The stationarity conditions follow from $\sum_i q_{k,i}^\star = 1$ and $\mathbf{R}_k(\mathbf{P}, \mathbf{q}_k^\star) \mathbf{w}_k^\star = v_k(\mathbf{P}) \mathbf{h}_{s,k}(\mathbf{P})$. Thus, the recovered solution satisfies all KKT conditions and is globally optimal for the convex robust combining subproblem. $\blacksquare$

### Appendix C: Mathematical Properties of CAFO

This appendix establishes the mathematical properties of the two key mechanisms in CAFO for the finite-scenario robust optimization problem.

#### C.1 Efficient Frequency Screening

> [!tip] Proposition 1
> For any feasible MA geometry $\mathbf{P}$, consider feasible dual variables $\bar{\mathbf{q}}_k \in \mathcal{Q}$ and receive combiners $\bar{\mathbf{w}}_k \in \mathcal{W}_k(\mathbf{P})$. Define
> $$
> L_k(\mathbf{P}) = \phi_k(\mathbf{P}, \bar{\mathbf{q}}_k), \qquad U_k(\mathbf{P}) = \max_i \bar{\mathbf{w}}_k^{\mathrm{H}} \mathbf{R}_{k,i}(\mathbf{P}) \bar{\mathbf{w}}_k.
> $$
> Any frequency satisfying $U_k(\mathbf{P}) < \max_j L_j(\mathbf{P})$ cannot attain the full-band worst-case objective.

*Proof:* For any feasible $\bar{\mathbf{q}}_k$, weak duality yields
$$
v_k(\mathbf{P}) = \min_{\mathbf{w}_k \in \mathcal{W}_k} \max_i J_{k,i}(\mathbf{P}, \mathbf{w}_k) \ge \min_{\mathbf{w}_k \in \mathcal{W}_k} \sum_i \bar{q}_{k,i} J_{k,i}(\mathbf{P}, \mathbf{w}_k) = L_k(\mathbf{P}).
$$
Primal feasibility further gives $v_k(\mathbf{P}) \le U_k(\mathbf{P})$. Hence, if $U_k(\mathbf{P}) < \max_j L_j(\mathbf{P})$, then
$$
v_k(\mathbf{P}) \le U_k(\mathbf{P}) < \max_j L_j(\mathbf{P}) \le \max_j v_j(\mathbf{P}) = V(\mathbf{P}).
$$
Therefore, frequency $k$ cannot be a full-band bottleneck at $\mathbf{P}$. $\blacksquare$

#### C.2 Reliable Position Updates

> [!tip] Proposition 2
> Let $\mathbf{P}^{(t)}$ and $\mathbf{P}^+$ be feasible MA geometries, and define $L(\mathbf{P}) = \max_k L_k(\mathbf{P})$ and $U(\mathbf{P}) = \max_k U_k(\mathbf{P})$. For $\Delta_t > 0$, $\alpha_t > 0$, and $c_a \in (0, 1)$, if
> $$
> U(\mathbf{P}^+) \le L(\mathbf{P}^{(t)}) - c_a \alpha_t \Delta_t, \tag{C.1}
> $$
> then
> $$
> V(\mathbf{P}^+) \le V(\mathbf{P}^{(t)}) - c_a \alpha_t \Delta_t < V(\mathbf{P}^{(t)}). \tag{C.2}
> $$
> Furthermore, feasible receive combiners can be recovered without exact inner optimization.

*Proof:* From Proposition 1, $L(\mathbf{P}) \le V(\mathbf{P}) \le U(\mathbf{P})$. Consequently,
$$
V(\mathbf{P}^+) \le U(\mathbf{P}^+) \le L(\mathbf{P}^{(t)}) - c_a \alpha_t \Delta_t \le V(\mathbf{P}^{(t)}) - c_a \alpha_t \Delta_t < V(\mathbf{P}^{(t)}).
$$
For a cached combiner $\widetilde{\mathbf{w}}_k$, a feasible combiner at $\mathbf{P}^+$ can be constructed as
$$
\bar{\mathbf{w}}_k^+ = \frac{\widetilde{\mathbf{w}}_k}{\mathbf{h}_{s,k}^{\mathrm{H}}(\mathbf{P}^+) \widetilde{\mathbf{w}}_k}, \tag{C.3}
$$
provided that the denominator is nonzero. Otherwise, for $\mathbf{h}_{s,k}(\mathbf{P}^+) \neq \mathbf{0}$, choose $\bar{\mathbf{w}}_k^+ = \mathbf{h}_{s,k}(\mathbf{P}^+) / \|\mathbf{h}_{s,k}(\mathbf{P}^+)\|_2^2$. Both constructions satisfy $(\bar{\mathbf{w}}_k^+)^{\mathrm{H}} \mathbf{h}_{s,k}(\mathbf{P}^+) = 1$. When the candidate upper bounds are constructed from these recovered combiners,
$$
\max_{k,i} J_{k,i}(\mathbf{P}^+, \bar{\mathbf{w}}_k^+) = U(\mathbf{P}^+) \le L(\mathbf{P}^{(t)}) - c_a \alpha_t \Delta_t.
$$
Thus, the recovered combiners satisfy the distortionless constraints and the certified full-band performance bound. $\blacksquare$

#### C.3 Impact of Inexact Inner Optimization

Conventional full-frequency SQP evaluates trial geometries using numerically obtained receive combiners. When the inner solutions are feasible but inexact, the evaluated objectives can be expressed as
$$
\widehat{V}_t = V(\mathbf{P}^{(t)}) + e_t, \qquad \widehat{V}_+ = V(\mathbf{P}^+) + e_+, \tag{C.4}
$$
where $e_t, e_+ \ge 0$ denote the inner optimization errors at the current and candidate geometries. Substituting these expressions into the numerical Armijo condition yields
$$
V(\mathbf{P}^+) - V(\mathbf{P}^{(t)}) \le -c_a \alpha_t \Delta_t + e_t - e_+. \tag{C.5}
$$
Therefore, the acceptance decision depends on the difference between the inner optimization errors. When $e_+ > e_t$, the numerical acceptance condition becomes more restrictive and may reject a candidate satisfying the exact sufficient-decrease condition. In contrast, the certified condition in (C.1) guarantees sufficient decrease through valid primal–dual bounds, without requiring exact inner solutions.