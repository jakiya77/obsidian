# Robust Wideband MA-Aided Anti-Jamming Reception Under DOA Uncertainty

Jiaqi Xiong, Jiangbo Si, Jiale Bai, Zan Li, and Naofal Al-Dhahir

Corresponding author: Jiangbo Si.

## Abstract

Movable antennas (MAs) enable a receiver to adjust its array geometry for improved interference suppression. Prior studies on interference suppression with movable antennas at the receiver have mainly considered narrowband channels. In wideband multipath channels, differences in path delays cause the relative phases of the jamming components to vary with frequency. An array geometry that effectively suppresses jamming at one frequency may therefore leave substantial residual interference at another. Errors in the estimated directions of arrival (DOAs) of the jamming paths further complicate the choice of a common geometry across the band. To address this problem, we propose a robust MA-aided receiver design for wideband uplink communications with bounded jamming-path DOA errors. We jointly optimize the antenna positions shared across the band and the receive combining weights at each frequency. The objective is to maximize the minimum output signal-to-interference-plus-noise ratio (SINR) over all combinations of sampled frequencies and DOA design scenarios. For a given array geometry, the robust combining problems can be solved independently across frequencies. We propose certified active-frequency optimization (CAFO) to reduce the cost of repeatedly solving these subproblems during position optimization. CAFO uses per-frequency primal--dual bounds to identify frequencies that may determine the worst-case cost at the current geometry. It also uses full-band bounds to verify sufficient decrease at trial geometries. Simulations show that full-band position optimization yields a higher mean worst-case output SINR than center-frequency position optimization. Compared with all-frequency sequential quadratic programming, CAFO substantially reduces design time while achieving a comparable worst-case output SINR.

## Keywords

Article submission, IEEE, IEEEtran, journal, LaTeX, paper, template, typesetting.

## Introduction

Sixth-generation (6G) and future wireless networks are expected to provide reliable, high-rate broadband access to a growing number of devices with limited time and frequency resources. In the uplink, a base station (BS) equipped with multiple antennas can separate users transmitting on the same time-frequency resources by exploiting differences in their spatial responses. This enables multiuser multiple-input multiple-output (MU-MIMO) reception. Adding antenna elements provides more spatial degrees of freedom for signal separation, but in a fully digital array it also requires more radio-frequency chains and increases the baseband processing load, raising hardware cost and power consumption  \[irshad2026wideband\]. Spatial filtering is one approach to jamming mitigation in wireless networks  \[pirayesh2022survey\]. With a fixed number of antenna elements, the receiver can adapt its combining weights to suppress interference  \[frost1972algorithm\]. Examples include jamming-resistant receivers for the massive MIMO uplink  \[do2018jamming\] and direction-based jamming detection and suppression in millimeter-wave massive MIMO networks  \[bagherinejad2021direction\].However, if the desired signal and the interference have similar spatial responses at a fixed array, combining weights that attenuate the interference may also attenuate the desired signal.

Movable antennas (MAs) allow the receiver to adjust the array geometry to the propagation and interference conditions while keeping the number of elements fixed  \[zhu2024opportunities, zhu2026tutorial\]. Each element can move within a limited region. Moving an element changes the phase of each propagation path at that element and hence the spatial responses of the desired signal and the interference  \[zhu2024model, ning2025architectures\]. Related approaches include fluid antenna systems (FASs), which select among receive ports to exploit differences in fading across positions  \[wong2021fluid, wong2022fama\], and reconfigurable intelligent surfaces (RISs), which modify the propagation channel by adjusting the surface response  \[irshad2026wideband\]. For an MA receiver, a geometry that makes the desired signal and the interference easier to distinguish allows the combiner to suppress interference more effectively. Selecting such a geometry requires comparing reception performance across candidate positions. In model-based designs, this comparison depends on the channel state information (CSI) available to the receiver.

### Related Work

Under perfect CSI, antenna positioning has been studied for both narrowband and wideband MA systems. In the narrowband setting, Ma et al. characterized the MIMO channel capacity achievable by optimizing the antenna positions  \[ma2024capacity\]. Joint design of antenna positions and beamforming weights has also been used to preserve array gain in a desired direction while placing nulls in undesired directions  \[zhu2023null\], and to form multiple beams  \[ma2024multibeam\]. For multiuser uplink reception, Xiao et al. jointly optimized the BS antenna positions, receive combining weights, and user transmit powers to maximize the minimum achievable rate among users  \[xiao2024uplink\]. In wideband systems, all subcarriers share the same antenna positions, so position optimization must account for the channel responses across subcarriers. Zhu et al. jointly optimized the transmit and receive antenna positions and the subcarrier power allocation to maximize the achievable rate over a frequency-selective channel  \[zhu2024wideband\]. For a multiuser MISO-OFDM downlink, Zheng et al. jointly optimized the antenna positions shared by all subcarriers and the transmit beamformers on individual subcarriers to maximize the average rate  \[zheng2026ofdm\].

When the CSI required for antenna positioning is imperfect, existing studies have taken two main approaches. The first is to estimate the channel and use the estimate to select antenna positions. In MA systems, measurements at a few positions can be used to estimate multipath parameters and reconstruct the channel at other candidate positions  \[ma2023cs, xiao2024cs\]. In wideband systems, this reconstruction also covers the frequency response across subcarriers  \[xiao2026widebandcs\]. For example, Dong et al. used the reconstructed channel response across frequencies and positions to select receive ports in a wideband FAS, with the aim of maximizing the channel gain of the weakest subcarrier  \[dong2026wbfasspatial\]. The second approach is to account explicitly for CSI uncertainty when optimizing antenna positions. Ma et al. considered both norm-bounded and random CSI errors in antenna position optimization for a MISO system  \[ma2025robust\], and Ni et al. incorporated angular uncertainty into resource allocation for a multiuser downlink  \[ni2026angular\].

Two studies more closely related to our work considered jamming suppression at MA receivers. Su et al. used a neural network to select antenna positions from imperfect estimates of the jamming directions of arrival (DOAs) and applied zero-forcing combining at the selected positions  \[su2026jamming\]. Chen et al. considered unknown jamming channels and used the sample covariance of the signals received at the current antenna positions to update the positions and compute the minimum variance distortionless response (MVDR) combining weights  \[chen2026ptrso\]. Both studies used narrowband array models. For a wideband receiver, it remains unclear how to select a common array geometry that supports effective jamming suppression across frequencies when the DOAs of the jamming paths are uncertain.

### Motivations and Contributions

In wideband reception, signals arriving along different paths from the same jammer add coherently at the array. Differences in path delays make their relative phases vary with frequency. Errors in the path DOAs also affect the spatial phase predicted for each path when an antenna moves. A geometry that yields a low residual interference level at one frequency under the estimated DOAs may therefore provide weaker suppression at the actual DOAs or at another frequency. Although the receiver can adjust the combining weights separately at each frequency, all frequencies share the same physical array. Moving an element to improve suppression at one frequency may thus make reception at another frequency more sensitive to DOA errors. We consider bounded errors in the jamming-path DOAs and jointly design the antenna positions and per-frequency receive combiners to maximize the worst-case output signal-to-interference-plus-noise ratio (SINR) over the sampled frequencies and admissible combinations of path DOAs.The main contributions of this work are as follows.

-   We formulate a robust wideband MA reception problem for a single jammer with multiple coherent propagation paths. At each frequency, the jamming channel model accounts for both the phase differences due to path delays and the spatial phase of each path, which depends on its DOA and the antenna positions. With unit gain on the desired channel and the same desired-signal power at all frequencies, maximizing the worst-case output SINR is equivalent to minimizing the worst-case output interference-plus-noise power. For a given array geometry, the robust combining problems can then be solved independently across frequencies. The largest of their optimal values determines the full-band cost of that geometry.

-   We develop CAFO, an antenna position optimization algorithm that uses per-frequency primal and dual bounds. As the antennas move, the frequency that determines the full-band cost can change. Solving the robust combining problem to high accuracy at every frequency for each trial geometry is therefore costly. For a finite set of DOA design scenarios, we construct an upper bound from a feasible combiner and a lower bound from a dual feasible solution at each frequency. If the upper bound at one frequency is below the lower bound at another, the former cannot determine the full-band cost at that geometry. CAFO uses this condition to select the frequencies that require accurate inner solves. We also derive a sufficient condition for accepting a position update by comparing the full-band upper bound at the trial geometry with the full-band lower bound at the current geometry. When this condition holds, the update reduces the full-band cost even if the inner combining problems are solved inexactly.

-   We conduct extensive simulations to evaluate the proposed MA-aided robust wideband reception scheme. The results show that optimizing the antenna positions improves worst-case reception performance across the band compared with a fixed array. For a representative bandwidth, full-band position optimization improves the mean worst-case output SINR by approximately 3.7 dB over center-frequency position optimization. When the jamming-path DOAs are imperfectly estimated, explicitly accounting for DOA uncertainty mitigates the performance loss associated with using only the nominal DOAs. Compared with all-frequency SQP, CAFO reduces the median design time by approximately $64.5\%$, with only a 0.04 dB difference in median worst-case output SINR. Overall, the proposed scheme improves reception reliability in wideband environments with uncertain jamming DOAs while reducing the computational effort and time required for receiver design.

The remainder of this paper is organized as follows. Section II presents the wideband multipath system model and the jamming-path DOA uncertainty model. Section III formulates the joint antenna positioning and receive combining problem and develops the CAFO algorithm. Section IV evaluates the proposed design through numerical simulations. Section V concludes the paper.

*Notation:* Boldface lowercase and uppercase letters denote vectors and matrices, respectively. The superscripts $(\cdot)^{\mathsf T}$ and $(\cdot)^{\mathrm H}$ represent transpose and conjugate transpose, respectively. The symbols $\|\cdot\|_2$, $\mathbb R$, and $\mathbb C$ denote the Euclidean norm, the set of real numbers, and the set of complex numbers, respectively.

## System Model

This section introduces the considered wideband MA-aided anti-jamming reception system, as illustrated in Fig. 1. The frequency-selective multipath channel model, jammer DOA uncertainty, and worst-case reception performance metric are then presented.

### Wideband Receiver With Movable Antennas

In this paper, we consider a wideband anti-jamming reception system with movable antennas (MAs), as shown in Fig. 1. The system consists of one transmitter, one jammer, and a receiver equipped with $M$ MAs. The transmitter transmits a single data stream, while the jammer transmits a jamming signal. Both signals arrive at the receiver via multiple propagation paths. The buildings and vehicles in the figure represent scatterers.

Since the jammer and the receiver are noncooperative, the receiver does not have direct access to the exact DOAs of the jamming paths. Although these DOAs can be estimated from the received signals, the estimated values may differ from their actual values. We therefore assume that the DOA of each jamming path lies within a bounded interval around its estimated value.

To suppress interference, the receive MAs can be independently moved within a two-dimensional region. The receiver adopts a fully digital architecture. Once determined, the antenna positions remain fixed during the reception interval and are shared across the entire operating band. Digital combining weights are designed separately for each frequency.

**Figure 1.** System model of the considered wideband MA-aided anti-jamming system under jammer DOA uncertainty.

![](0.pdf)

Let $\boldsymbol{p}_m=[x_m,y_m]^{\mathsf T}\in\mathbb R^2$ be the position of MA $m$, and let $\boldsymbol{P}=[\boldsymbol{p}_1,\ldots,\boldsymbol{p}_M]^{\mathsf T} \in\mathbb R^{M\times2}$ collect the antenna coordinates. The feasible position set is

$$
\begin{aligned}
			\mathcal P=\big\{\boldsymbol{P}:\;&\boldsymbol{p}_m\in\mathcal R,\ \forall m,\\
			&\|\boldsymbol{p}_m-\boldsymbol{p}_n\|_2\ge d_{\min},\ \forall m<n\big\},
		\end{aligned}
\tag{1}
$$

where $\mathcal R=[-A/2,A/2]\times[-A/2,A/2]$ is a square movement region with side length $A$ and $d_{\min}$ is the minimum inter-element spacing.

Let $f_c$ and $B$ denote the center frequency and operating bandwidth, respectively. The wideband channel is characterized over the continuous frequency interval $[f_c-B/2,f_c+B/2]$. For numerical evaluation, we consider $K$ uniformly spaced frequency samples, given by

$$
f_k=f_c-\frac{B}{2}
        +\frac{(k-1)B}{K-1},
        \quad k=1,\ldots,K.
\tag{2}
$$

Under a far-field plane-wave model, the steering vector is

$$
\boldsymbol{a}(f,\theta;\boldsymbol{P})
		=\left[\exp\!\left(\mathrm{j}\frac{2\pi f}{c}
		\boldsymbol{p}_m^{\mathrm T}\boldsymbol{u}(\theta)\right)\right]_{m=1}^{M},
\tag{3}
$$

where $c$ is the propagation speed and $\boldsymbol{u}(\theta)=[\cos\theta,\sin\theta]^{\mathrm T}$. We consider azimuthal DOA uncertainty, with the elevation angles assumed to be fixed.

### Frequency-Selective Multipath Channels

Both the desired signal and the jamming signal experience coherent multipath propagation. For $q\in\{s,j\}$, let $L_q$ denote the number of paths, and let $\alpha_{q,\ell}$, $\tau_{q,\ell}$, and $\theta_{q,\ell}$ be the complex gain, propagation delay, and azimuth of path $\ell$, respectively. At frequency $f_k$, the corresponding channel vector is

$$
\begin{aligned}
			\boldsymbol{h}_{q,k}(\boldsymbol{P})
			=\sum_{\ell=1}^{L_q}&\alpha_{q,\ell}
			\exp\!\left[-\mathrm{j}2\pi(f_k-f_c)\tau_{q,\ell}\right]\\[-1pt]
			&\times\boldsymbol{a}(f_k,\theta_{q,\ell};\boldsymbol{P}).
		\end{aligned}
\tag{4}
$$

The phase at the center frequency associated with each propagation delay is absorbed into $\alpha_{q,\ell}$.

The desired-signal CSI is assumed known,whereas the DOAs of the jammer's multipath components are imperfectly estimated. Specifically, the actual DOA of the $\ell$-th jamming path is modeled as

$$
\theta_{j,\ell}=\widehat{\theta}_{j,\ell}+\delta_\ell,
		\qquad |\delta_\ell|\leq\Delta,\quad \ell=1,\ldots,L_j,
\tag{5}
$$

where $\widehat{\theta}_{j,\ell}$ and $\delta_\ell$ denote the nominal DOA and its estimation error, respectively. The remaining jammer channel parameters are assumed known to isolate the impact of DOA estimation errors. Let $\boldsymbol{\delta}=[\delta_1,\ldots,\delta_{L_j}]^{\mathsf T}$ denote the joint DOA error vector. The uncertainty set is given by

$$
\mathcal U(\Delta)=\left\{\boldsymbol{\delta}\in\mathbb R^{L_j}:
		|\delta_\ell|\leq\Delta,\ \forall\ell\right\}.
\tag{6}
$$

The DOA error of each jamming path is shared across all frequency samples.

### Received Signal and Worst-Case SINR

At the $k$-th sampled frequency, the received vector is modeled as

$$
\begin{aligned}
			\boldsymbol{y}_k={}&\sqrt{P_s}\,\boldsymbol{h}_{s,k}(\boldsymbol{P})s_k\\
			&+\sqrt{P_j}\,\boldsymbol{h}_{j,k}(\boldsymbol{P},\boldsymbol{\delta})j_k
			+\boldsymbol{n}_k,
		\end{aligned}
\tag{7}
$$

Here, $P_s$ and $P_j$ denote the desired-signal and jammer powers, respectively. The source signals $s_k$ and $j_k$ are assumed to be uncorrelated with unit power, and the additive noise follows $\boldsymbol{n}_k\sim\mathcal{CN}(\boldsymbol 0,\sigma^2\boldsymbol{I}_M)$.

Let $\boldsymbol{w}_k\in\mathbb C^M$ be the receive combining vector at frequency $f_k$. The output $z_k=\boldsymbol{w}_k^{\mathrm H}\boldsymbol{y}_k$ has SINR

$$
\gamma_k(\boldsymbol{P},\boldsymbol{w}_k,\boldsymbol{\delta})=
		\frac{P_s\big|\boldsymbol{w}_k^{\mathrm H}\boldsymbol{h}_{s,k}(\boldsymbol{P})\big|^2}
		{P_j\big|\boldsymbol{w}_k^{\mathrm H}\boldsymbol{h}_{j,k}(\boldsymbol{P},\boldsymbol{\delta})\big|^2
			+\sigma^2\|\boldsymbol{w}_k\|_2^2}.
\tag{8}
$$

We impose the distortionless-response normalization

$$
\boldsymbol{w}_k^{\mathrm H}\boldsymbol{h}_{s,k}(\boldsymbol{P})=1,
		\quad k=1,\ldots,K,
\tag{9}
$$

so that the desired-signal output power is $P_s$. The sampled-band worst-case SINR is then defined as

$$
\gamma_{\mathrm{wc}}\big(\boldsymbol{P},\{\boldsymbol{w}_k\}\big)
		=\min_{\substack{1\le k\le K\\\boldsymbol{\delta}\in\mathcal U(\Delta)}}
		\gamma_k(\boldsymbol{P},\boldsymbol{w}_k,\boldsymbol{\delta}).
\tag{10}
$$

The next section formulates the joint optimization of the common MA geometry $\boldsymbol{P}$ and the frequency-dependent combining vectors $\{\boldsymbol{w}_k\}_{k=1}^{K}$.

## Robust Wideband MA Design

### Problem Formulation and Challenges

Based on the system model in Section II, we jointly optimize the common MA positions and frequency-dependent receive combining vectors to maximize the worst-case SINR over the operating band and the bounded jammer DOA uncertainty set. The resulting problem is formulated as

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

Here, all frequency samples share the same MA geometry $\boldsymbol{P}$, whereas each frequency sample employs an independently designed combining vector $\boldsymbol{w}_k$.

Under the distortionless response constraint, the desired-signal output power is fixed at $P_s$. Define the interference-plus-noise covariance matrix and the corresponding output power as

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

Accordingly, the SINR can be expressed as $\gamma_k=P_s/J_k$. Since $P_s$ is constant and $J_k>0$, maximizing the worst-case SINR is equivalent to minimizing the maximum interference-plus-noise output power. Problem (11) can therefore be equivalently rewritten as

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

Despite the equivalent reformulation, the resulting problem remains challenging. First, the continuous joint DOA uncertainty requires worst-case interference evaluation. Second, the common MA geometry affects the frequency-dependent desired and jamming channels, leading to competing position sensitivities across the operating band. Third, the minimum inter-element spacing constraints introduce nonconvexity, while changes in the worst-case frequency and DOA realization may lead to a nonsmooth objective.

Moreover, each MA position update generally requires repeated robust combining optimization across all frequency samples, resulting in substantial computational overhead during iterative position optimization. These challenges motivate a structural reformulation that exploits frequency-wise separability and the dual structure of robust combining.

### Structural Problem Reformulation

To make the continuous DOA uncertainty tractable, we introduce a finite set of joint DOA-error scenarios $\mathcal D=\{\boldsymbol{\delta}^{(i)}\}_{i=1}^{N_d} \subset\mathcal U(\Delta)$. Each scenario specifies the DOA errors of all jamming paths and is shared across frequency samples. Defining $\boldsymbol{R}_{k,i}(\boldsymbol{P}) =\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{\delta}^{(i)})$ and $J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k) =\boldsymbol{w}_k^{\mathrm H} \boldsymbol{R}_{k,i}(\boldsymbol{P})\boldsymbol{w}_k$, we obtain the finite-scenario approximation of (13):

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

The scenario discretization approximates the continuous uncertainty set; the subsequent reformulations are exact for the resulting finite-scenario problem.

Although all frequencies share the same MA positions, their combining constraints are independent for a fixed $\boldsymbol{P}$. Let $\mathcal W_k(\boldsymbol{P}) =\{\boldsymbol{w}_k: \boldsymbol{w}_k^{\mathrm H} \boldsymbol{h}_{s,k}(\boldsymbol{P})=1\}$ and define the optimal robust output power at frequency $f_k$ as

$$
v_k(\boldsymbol{P})
=
\min_{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})}
\max_{1\le i\le N_d}
J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k).
\tag{15}
$$

The independence of the combining variables across frequency samples yields

$$
\begin{aligned}
&\min_{\{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})\}}
\max_{k,i}J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k)\\
&\qquad=\max_{1\le k\le K}v_k(\boldsymbol{P}).
\end{aligned}
\tag{16}
$$

The proof is provided in Appendix A. Thus, the combining vectors can be optimized separately across frequencies for any fixed MA geometry.

It remains to evaluate $v_k(\boldsymbol{P})$, which involves competing worst-case DOA scenarios. For a fixed $\boldsymbol{P}$, the single-frequency problem admits the convex epigraph formulation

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

Since $\boldsymbol{R}_{k,i}(\boldsymbol{P}) \succ\boldsymbol 0$ and Slater's condition holds whenever $\boldsymbol{h}_{s,k}(\boldsymbol{P})\neq\boldsymbol 0$, strong duality applies.

Introducing the scenario multipliers $\boldsymbol{q}_k$ gives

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

For any $\boldsymbol{q}_k\in\mathcal Q$, the corresponding weighted combining problem has the MVDR solution

$$
\boldsymbol{w}_k(\boldsymbol{P},\boldsymbol{q}_k)
=
\frac{\boldsymbol{R}_k^{-1}\boldsymbol{h}_{s,k}}
{\boldsymbol{h}_{s,k}^{\mathrm H}
\boldsymbol{R}_k^{-1}\boldsymbol{h}_{s,k}},
\tag{19}
$$

where the arguments of $\boldsymbol{R}_k$ and $\boldsymbol{h}_{s,k}$ are omitted for compactness. Its optimal value is

$$
\phi_k(\boldsymbol{P},\boldsymbol{q}_k)
=
\frac{1}{
\boldsymbol{h}_{s,k}^{\mathrm H}
\boldsymbol{R}_k^{-1}\boldsymbol{h}_{s,k}
}.
\tag{20}
$$

Consequently, strong duality gives

$$
v_k(\boldsymbol{P})
=
\max_{\boldsymbol{q}_k\in\mathcal Q}
\phi_k(\boldsymbol{P},\boldsymbol{q}_k).
\tag{21}
$$

An optimal combining vector is recovered by substituting an optimal dual solution $\boldsymbol{q}_k^\star$ into (19). The detailed proof, including the KKT optimality conditions, is given in Appendix B.

Combining the frequency-wise decomposition and the strong-duality reformulation, the finite-scenario problem reduces to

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

This reformulation eliminates the explicit combining variables while preserving their optimal robust response for each fixed MA geometry. Nevertheless, the resulting position optimization remains nonconvex and potentially nonsmooth due to the geometric constraints and the switching of worst-case frequencies and dual solutions. Moreover, repeated robust combining optimization across all frequency samples incurs substantial computational overhead during iterative position updates.

To address these challenges, We exploit the strong-duality-based reformulation of the robust combining subproblems to derive computable bounds on their optimal values. These bounds enable certified frequency screening and selective refinement without fully solving every inner subproblem. Building upon the primal-dual bounds, we develop a certified active-frequency optimization (CAFO) algorithm that adaptively identifies potential bottleneck frequencies and selectively refines the robust combining subproblems to reduce computational overhead during wideband MA position optimization.

### Proposed Certified Active-Frequency Optimization Algorithm

The main challenge in wideband MA reception arises from the shared antenna geometry and the worst-frequency performance criterion. A position update affects the robust reception performance across all frequencies and may shift the full-band bottleneck. Position optimization must therefore improve the current bottleneck while identifying newly emerging ones.

Conventional all-frequency SQP evaluates each trial geometry by solving the robust combining problems at all frequencies. This approach accounts for cross-frequency bottleneck migration but requires repeated inner optimizations during line search. However, only a subset of frequencies may determine the current worst-case objective. Reducing unnecessary inner solves without overlooking potential bottlenecks is therefore essential for computational efficiency.

The accuracy of these inner solutions also affects outer position updates. Conventional SQP evaluates trial geometries using numerical inner solutions and applies the Armijo line-search criterion. Inexact inner optimization may overestimate the trial objective. The analysis in Appendix C shows that the numerical Armijo condition depends on the difference between inner optimization errors at the current and trial geometries. A larger error at the trial geometry makes the acceptance condition more restrictive and may cause conservative rejection of a trial satisfying the exact sufficient-decrease condition. Thus, inner optimization affects both the computational cost and the reliability of outer position updates.

To address these challenges, we propose a certified active-frequency optimization (CAFO) algorithm with two complementary mechanisms. The first is *efficient frequency screening*, which uses primal--dual bounds to identify frequencies that may determine the worst-case objective at the current geometry. The working set is constructed at the beginning of each outer iteration, reducing unnecessary inner refinement and position-gradient evaluations.

The second mechanism is *reliable position updates*. It uses a lower bound at the current geometry and an upper bound at a trial geometry to guarantee sufficient decrease for accepted updates despite inexact inner solutions. All sampled frequencies participate in the trial acceptance test. During backtracking, the working set and the search direction remain fixed; refining a trial-frequency subproblem updates its bounds and feasible combiner without rebuilding the position-update QP.

#### Efficient Frequency Screening

Let $\boldsymbol{x}=\operatorname{vec}(\boldsymbol{P})/\lambda_c\in \mathbb{R}^{2M}$, where $\lambda_c=c/f_c$. For each frequency, consider a dual-feasible vector $\bar{\boldsymbol{q}}_k\in\mathcal{Q}$ and a distortionless combiner $\bar{\boldsymbol{w}}_k\in\mathcal{W}_k(\boldsymbol{x})$. Define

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

These bounds require only feasible primal and dual variables. A cached dual vector remains feasible after an MA position update because $\mathcal{Q}$ is geometry-independent; a cached combiner can be normalized to meet the new distortionless constraint. Thus, bounds can be updated without fully resolving every inner problem.

Set $L(\boldsymbol{x})=\max_k L_k(\boldsymbol{x})$ and $U(\boldsymbol{x})=\max_k U_k(\boldsymbol{x})$. Since $L(\boldsymbol{x})\le V(\boldsymbol{x})\le U(\boldsymbol{x})$,

$$
U_k(\boldsymbol{x})<L(\boldsymbol{x})
\quad\Longrightarrow\quad
k\notin\arg\max_j v_j(\boldsymbol{x}).
\tag{24}
$$

According to Proposition 1, frequencies satisfying (24) can be safely excluded from the current worst-frequency set. The proof is provided in Appendix C.

We maintain the working frequency set

$$
\mathcal{A}_t=\left\{k:\;
U_k(\boldsymbol{x}^{(t)})\ge
L(\boldsymbol{x}^{(t)})-\epsilon_t\right\},
\quad\epsilon_t\ge0.
\tag{25}
$$

It contains all current worst frequencies and retains additional near-bottleneck candidates. Inner solutions are selectively refined when tighter bounds or position sensitivities are needed.

#### Reliable Position Updates

Let $\boldsymbol{x}_m$ denote the normalized position of antenna $m$, with coordinates $x_{m,d}=p_{m,d}/\lambda_c$, and let $\boldsymbol{x}$ stack the $M$ normalized positions. The steering coefficient $a_m(f_k,\theta;\boldsymbol{x})$ is evaluated at the physical position $\lambda_c\boldsymbol{x}_m$.

For a fixed feasible dual vector $\boldsymbol{q}_k$, the function $\phi_k(\boldsymbol{x},\boldsymbol{q}_k)$ is differentiable when $\boldsymbol{h}_{s,k}(\boldsymbol{x})\ne\boldsymbol{0}$. Its derivative with respect to coordinate $x_r$ is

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

where $\boldsymbol{w}_k$ is the MVDR solution in (19) for the same $\boldsymbol{q}_k$. The steering derivative is

$$
\frac{\partial a_m(f_k,\theta;\boldsymbol{x})}{\partial x_{m,d}}
=\mathrm{j}2\pi\frac{f_k}{f_c}
u_d(\theta)a_m(f_k,\theta;\boldsymbol{x}).
\tag{27}
$$

The channel and covariance derivatives follow by the chain rule.

At the current accepted position $\boldsymbol{x}^{(t)}$, let $\widehat{\boldsymbol{q}}_{k,t}$ be a refined dual-feasible vector for $k\in\mathcal{A}_t$. Define $\ell_{k,t}=\phi_k(\boldsymbol{x}^{(t)},\widehat{\boldsymbol{q}}_{k,t})$ and $\boldsymbol{g}_{k,t}=\nabla_{\boldsymbol{x}} \phi_k(\boldsymbol{x}^{(t)},\widehat{\boldsymbol{q}}_{k,t})$. These quantities define local first-order models with the dual vectors held fixed. The search direction $\boldsymbol{d}_t$ is obtained by solving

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

where $\boldsymbol{r}_{mn}^{(t)}= \boldsymbol{x}_m^{(t)}-\boldsymbol{x}_n^{(t)}$, $\bar d_{\min}=d_{\min}/\lambda_c$, and $\mathcal{X}_{\mathrm{box}}= [-A/(2\lambda_c),A/(2\lambda_c)]^{2M}$. The linearized spacing constraints give an inner approximation of the feasible set. Starting from a feasible position, the scaled step $\alpha\boldsymbol{d}_t$ preserves the box and spacing constraints for $0\le\alpha\le1$.

Define the local model $m_t(\boldsymbol{d})=\max_{k\in\mathcal{A}_t} \{\ell_{k,t}+\boldsymbol{g}_{k,t}^{\mathrm T}\boldsymbol{d}\}$ and the predicted reduction $\Delta_t=m_t(\boldsymbol{0})-m_t(\boldsymbol{d}_t)$. For $\Delta_t>0$, CAFO evaluates the trial position $\boldsymbol{x}^{+}=\boldsymbol{x}^{(t)}+\alpha\boldsymbol{d}_t$ and evaluates bounds at all $K$ frequencies. The working set $\mathcal{A}_t$ and direction $\boldsymbol{d}_t$ stay fixed during backtracking. A frequency outside $\mathcal{A}_t$ can therefore influence acceptance through its trial bounds. The working set is formed anew at the start of the next outer iteration.

In all-frequency SQP, the numerical Armijo comparison depends on the difference between the inner-solver errors at the current and trial positions, as shown in Appendix C-C. For a given numerical acceptance threshold, an inexact trial evaluation can exceed that threshold even when another feasible combiner bank yields an upper bound below it.

CAFO instead uses a lower bound at the current position and an upper bound at the trial position. Specifically, define $L_t=L(\boldsymbol{x}^{(t)})$, $U_+=U(\boldsymbol{x}^{+})$, and $L_+=L(\boldsymbol{x}^{+})$, where $L$ and $U$ are the full-band objective bounds. The sufficient-decrease test is

$$
U_+\le T_t(\alpha),\qquad
T_t(\alpha)=L_t-c_a\alpha\Delta_t,\qquad 0<c_a<1.
\tag{29}
$$

Writing $V_t=V(\boldsymbol{x}^{(t)})$ and $V_+=V(\boldsymbol{x}^{+})$, the test is equivalent to

$$
V_t-V_+
\ge c_a\alpha\Delta_t
  +\underbrace{(V_t-L_t)}_{\text{current lower-bound gap}}
  +\underbrace{(U_+-V_+)}_{\text{trial upper-bound gap}}.
\tag{30}
$$

Both gaps are nonnegative, so an accepted step decreases the objective by at least $c_a\alpha\Delta_t$. The two gaps determine how much additional decrease is needed for certification. Refining the feasible trial combiners can reduce the trial upper-bound gap by lowering $U_+$.

If $L_+>T_t(\alpha)$, the trial cannot satisfy the certified acceptance condition and is rejected. If $L_+\le T_t(\alpha)<U_+$, CAFO selectively refines frequencies satisfying $U_{k,+}>T_t(\alpha)$. After each refinement, the corresponding primal--dual bounds and feasible combiner are updated, and the full-frequency extrema $L_+=\max_k L_{k,+}$ and $U_+=\max_k U_{k,+}$ are recomputed. The best feasible primal and dual iterates are retained so that refinement does not increase an upper bound or decrease a lower bound at the same geometry.

Refinement stops when the acceptance decision is resolved or the prescribed finite budget is exhausted. A trial is accepted only if $U_+\le T_t(\alpha)$; otherwise, the step size is reduced. Upon acceptance, CAFO retains the trial caches, including the feasible combiners that produced the accepted upper bound. If no trial is accepted, the current geometry and its caches are retained and the trust-region radius is reduced.

Each outer iteration solves the position-update QP at most once. The working set $\mathcal A_t$, the computed direction $\boldsymbol{d}_t$, and the current-position lower bound $L_t$ remain fixed throughout backtracking. A frequency outside $\mathcal A_t$ can affect trial acceptance through its bounds, but it is not added to the current QP. The working set is reconstructed at the beginning of the next outer iteration.

Proposition 2 in Appendix C establishes sufficient decrease and feasible combiner recovery. Algorithm 1 summarizes the procedure.

**Algorithm 1: Certified Active-Frequency Optimization (CAFO)**
- **Require**  Feasible initial geometries, design scenarios $\mathcal D$, outer iteration limit $T$, finite inner refinement budgets and tolerances, $\rho_0>0$, $\mu_t>0$, $0<\beta_\rho<1$, $0<\alpha_{\min}\le1$, and $0<c_a<1$.
- **Ensure**  Selected geometry $\boldsymbol{x}^\star$ and feasible combiners $\{\boldsymbol{w}_k^\star\}_{k=1}^{K}$.
- **State**  $U_{\mathrm{best}}\gets+\infty$.
- **For** {each initial geometry $\boldsymbol{x}^{(0)}$}
  - **State**  Initialize $\rho_0$ and feasible primal--dual caches.
  - **For** {$t=0,\ldots,T-1$}
    - **State**  Update all current-position bounds and form $\mathcal A_t$ using (25).
    - **State**  Refine the inner solutions for $k\in\mathcal A_t$ within the prescribed budgets; update the current-position caches and construct the local models.
    - **State**  $L_t\gets\max_k L_k(\boldsymbol{x}^{(t)})$.
    - **State**  Solve (28) once for $\boldsymbol{d}_t$.
    - **State**  $\mathrm{accepted}\gets\mathrm{false}$, $\alpha\gets0$.
    - **If** {the QP succeeds}
      - **State**  $\Delta_t\gets m_t(\boldsymbol0)-m_t(\boldsymbol{d}_t)$.
      - **If** {$\Delta_t>0$}
        - **State**  $\alpha\gets1$.
      - **EndIf** 
    - **EndIf** 
    - **While** {$\alpha>0$ and $\alpha\ge\alpha_{\min}$}
      - **State**  Keep $\mathcal A_t$, $\boldsymbol{d}_t$, and $L_t$ fixed.
      - **State**  $\boldsymbol{x}^+\gets \boldsymbol{x}^{(t)}+\alpha\boldsymbol{d}_t$.
      - **If** {$\boldsymbol{x}^+$ is infeasible}
        - **State**  $\alpha\gets\alpha/2$.
        - **State**  **continue**.
      - **EndIf** 
      - **State**  Construct feasible trial caches and evaluate $L_{k,+}$ and $U_{k,+}$ for every $k=1,\ldots,K$.
      - **State**  $L_+\gets\max_k L_{k,+}$, $U_+\gets\max_k U_{k,+}$.
      - **State**  $T_t(\alpha)\gets L_t-c_a\alpha\Delta_t$.
      - **While** {$L_+\le T_t(\alpha)<U_+$ and refinement budget remains}
        - **State**  Select a frequency with $U_{k,+}>T_t(\alpha)$ and remaining refinement budget.
        - **State**  Refine its inner solution and update its bounds and trial caches, retaining the best feasible iterates.
        - **State**  $L_+\gets\max_k L_{k,+}$, $U_+\gets\max_k U_{k,+}$.
      - **EndWhile** 
      - **If** {$U_+\le T_t(\alpha)$}
        - **State**  $\boldsymbol{x}^{(t+1)} \gets\boldsymbol{x}^+$; retain the trial caches.
        - **State**  $\rho_{t+1}\gets\rho_t$.
        - **State**  $\mathrm{accepted} \gets\mathrm{true}$.
        - **State**  **break**.
      - **EndIf** 
      - **State**  $\alpha\gets\alpha/2$.
    - **EndWhile** 
    - **If** {$\mathrm{accepted}=\mathrm{false}$}
      - **State**  $\boldsymbol{x}^{(t+1)} \gets\boldsymbol{x}^{(t)}$; retain the current-position caches.
      - **State**  $\rho_{t+1}\gets\beta_\rho\rho_t$.
    - **EndIf** 
  - **EndFor** 
  - **State**  Evaluate $U_{\mathrm{end}}$ for the retained combiner bank over all sampled frequencies and scenarios in $\mathcal D$.
  - **If** {$U_{\mathrm{end}}<U_{\mathrm{best}}$}
    - **State**  $U_{\mathrm{best}}\gets U_{\mathrm{end}}$.
    - **State**  Retain $\boldsymbol{x}^{(T)}$ and its combiners as $\boldsymbol{x}^\star$ and $\{\boldsymbol{w}_k^\star\}_{k=1}^{K}$.
  - **EndIf** 
- **EndFor** 

### Computational Complexity

We analyze the serial arithmetic complexity of CAFO using dense matrix operations. Let $a_t=|\mathcal A_t|$ denote the working-set size at outer iteration $t$, and let $b_t$ denote the number of attempted trial steps during backtracking, including those rejected by the geometric feasibility check. Each outer iteration attempts at most one position-update QP. Inner and outer iteration counts are retained explicitly because they depend on the channel realization and the prescribed tolerances.

#### Bound Evaluation and Inner Refinement

At a given geometry and frequency, generating the desired channel and the $N_d$ jamming-channel scenarios requires $\mathcal O(ML_s+MN_dL_j)$ operations. For a feasible dual vector $\boldsymbol{q}_k$, forming the weighted covariance matrix requires $\mathcal O(N_dM^2)$ operations. The corresponding dual value and MVDR combiner are obtained by solving an $M$-dimensional linear system, with a dense factorization cost of $\mathcal O(M^3)$.

For a feasible combiner, the primal upper bound is evaluated as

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

where $\boldsymbol{h}_{j,k}^{(i)}$ denotes the jamming channel under the $i$th design scenario. This evaluation costs $\mathcal O(MN_d)$ operations. Define

$$
C_{\mathrm b}
=
ML_s+MN_dL_j+N_dM^2+M^3.
\tag{32}
$$

A full-frequency bound evaluation therefore costs $\mathcal O(KC_{\mathrm b})$.

The inner problems are refined using projected gradient ascent on the dual simplex with backtracking. At a fixed geometry, the channel vectors are reused. Each dual objective and gradient evaluation costs $\mathcal O(M^3+N_dM^2)$, while a sorting-based simplex projection costs $\mathcal O(N_d\log N_d)$. Define

$$
C_{\mathrm d}
=
M^3+N_dM^2+N_d\log N_d.
\tag{33}
$$

An inner solve with $I_{\mathrm{in}}$ iterations and at most $B_{\mathrm{in}}$ backtracking trials per iteration requires

$$
\mathcal O\!\left(
(1+I_{\mathrm{in}}B_{\mathrm{in}})
C_{\mathrm d}
\right)
\tag{34}
$$

operations, excluding channel generation.

#### Position Update

The position gradient is evaluated by exploiting the fact that moving one antenna changes only the corresponding channel entry. Once the combiner is available, evaluating all position derivatives at one frequency requires $\mathcal O(ML_s+MN_dL_j+MN_d)$ additional operations. Allowing the combiner to be recomputed gives the conservative bound $\mathcal O(a_tC_{\mathrm b})$ for constructing the gradients over the working set.

The position-update QP has $n=2M+1$ real variables. After combining the box and trust-region constraints into coordinate bounds, the number of linear inequalities is

$$
n_{\mathrm c,t}
=
a_t+\frac{M(M-1)}{2}+4M.
\tag{35}
$$

For a dense interior-point implementation that eliminates the inequality slack variables, a conservative arithmetic estimate is $\mathcal O(Q_t)$, where

$$
Q_t
=
I_{\mathrm{qp},t}
\left(n^3+n_{\mathrm c,t}n^2\right),
\tag{36}
$$

and $I_{\mathrm{qp},t}$ denotes the number of internal QP iterations. This estimate does not exploit sparsity in the spacing constraints.

#### Overall Complexity

Let $D_t$ denote the total number of additional dual evaluation and projection steps used for inner refinement at the current geometry and all trial geometries in iteration $t$, including inner backtracking. Initial bound evaluations are excluded from $D_t$. When the full-frequency extrema are maintained by direct scans, each refinement update incurs an additional $\mathcal O(K)$ cost. A conservative per-iteration complexity bound is therefore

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

The four terms account for full-frequency bound checks, selective inner refinement and bound maintenance, position-gradient construction, and the single position-update QP, respectively. The bound also covers geometric feasibility checks for rejected trial steps. Reusing the bounds cached at the current geometry can reduce the first term.

After the outer iterations, Algorithm 1 evaluates the retained combiner bank without performing additional inner optimization. With the final channel vectors cached, this evaluation costs $\mathcal O(KMN_d)$. For one initial geometry and $T$ outer iterations, the overall complexity is bounded by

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

For multiple initial geometries, the costs are summed over all starts.

For comparison, an all-frequency method that solves every inner problem at the current and trial geometries incurs an inner optimization cost of approximately

$$
\mathcal O\!\left(
(1+b_t)K\bar n_{\mathrm d}C_{\mathrm d}
\right)
\tag{39}
$$

at a matched number of trial evaluations, where $\bar n_{\mathrm d}$ is the average number of dual evaluation and projection steps per inner solve.

CAFO reduces repeated inner optimization through selective refinement. A smaller working set also reduces gradient computation and the number of frequency constraints in the QP. However, full-frequency bound checks are retained. The computational savings therefore depend on the realized working-set sizes and refinement effort; a lower worst-case asymptotic complexity order than the all-frequency method is not guaranteed.

## Numerical Results

We evaluate how the choice of antenna positions affects the worst-case output SINR across the band as the bandwidth, jamming power, and DOA uncertainty vary. We then compare CAFO with the all-frequency SQP benchmark in terms of reception performance and design time, and examine the computational savings from frequency screening and bound-based position updates.

### Simulation Setup

We consider a single-user uplink with one desired transmitter, one jammer, and a receiver equipped with $M=4$ movable antennas. Both signals arrive at the receiver via multiple propagation paths. The receive antennas can move within a common square region of side length $A=0.28$ m ($A/\lambda_c \approx 1.54$), where $\lambda_c=c/f_c$ is the wavelength at $f_c=1.65$ GHz. The minimum inter-antenna spacing is $d_{\min}=\lambda_c/2$.For an operating bandwidth $B>0$, we evaluate the receiver at $K=64$ uniformly spaced frequencies from $f_c-B/2$ to $f_c+B/2$, including both band edges. All frequencies share the same antenna positions, while each frequency has its own receive combiner.

The desired signal and the jamming signal each arrive over three paths. The path contributions from each source are added coherently at each antenna and frequency. The receiver knows the desired channel and the gains and delays of the jamming paths. Each jamming-path DOA has a bounded estimation error with half-width $\Delta=5^\circ$. A DOA error scenario specifies one angular offset per jamming path, and the same offsets apply across the band. The jamming-path delays span $50$ ns. We set the desired source power to $P_s=1$ and the noise variance at each receive antenna to $\sigma^2=0.4$. The bandwidth sweep and the ablation study use $P_j=100$, corresponding to a source J/S of $10\log_{10}(P_j/P_s)=20$ dB.

For the bandwidth sweep and the ablation study, we use $100$ channel realizations. The nominal path angles and delays are fixed across realizations, while the phases of the nondominant path gains are drawn independently for each realization. The robust design uses $48$ joint DOA error scenarios. We evaluate each design on a separate audit set that includes independently drawn angular offsets and all joint angular corners. For each realization, we first take the minimum output SINR over the sampled frequencies and audit scenarios. We then average these per-realization values in dB to obtain the mean joint worst-case SINR. The empirical reception success rate is the fraction of tested realizations for which the joint worst-case SINR is at least $0$ dB.

### Effect of Full-Band Antenna Position Optimization

**Figure 2.** Robustness to DOA uncertainty. (a) Mean joint worst-case SINR versus DOA uncertainty half-width. (b) Reception success rate versus DOA uncertainty half-width at a $0$-dB SINR threshold.

![](Figures/fig_2_doa_robustness.pdf)

**Figure 3.** Wideband reception performance. (a) Per-frequency worst-case SINR over a $300$-MHz band for a representative channel realization. (b) Mean joint worst-case SINR versus operating bandwidth with a fixed jamming path delay span of $50$~ns.

![](Figures/fig_4_fullband_sinr_and_bandwidth.pdf)

Fig. 3(a) shows the worst-case SINR over the audit DOA scenarios at each of the 64 frequency points. The minimum SINR across these frequencies determines the joint worst-case SINR for the considered channel realization. Although Center-MA-Robust achieves an SINR of nearly $8$ dB at $1.615$ GHz, its SINR drops to approximately $-0.5$ dB at $1.529$ GHz. In contrast, Full-Frequency Robust MA and CAFO achieve minimum SINRs of approximately $2.0$ and $1.9$ dB, respectively, yielding improvements of about $2.5$ and $2.4$ dB over Center-MA-Robust. These results show that a higher SINR at individual frequencies does not necessarily lead to better worst-case reception performance over the entire band. Moreover, the worst-case frequency of Center-MA-Robust lies within the band rather than at its center or edges, highlighting the limitation of evaluating only a few predefined frequencies.

Fig. 3(b) shows the mean joint worst-case SINR versus operating bandwidth. At $B=40$ MHz, Full-Frequency Robust MA achieves approximately $2.6$ dB, compared with $-1.1$ dB for Center-MA-Robust. As the bandwidth increases to $300$ MHz, the corresponding SINRs decrease to approximately $2.0$ and $-2.0$ dB, respectively. The performance gap increases from $3.7$ to $4.0$ dB. This is because a larger bandwidth increases the variation in relative phases among jamming paths with different delays. Consequently, antenna positions optimized at the center frequency may not provide effective interference suppression at other frequencies. CAFO achieves performance close to that of Full-Frequency Robust MA across all tested bandwidths, demonstrating the effectiveness of frequency screening for wideband robust antenna position optimization.

### Effect of Jamming Power

**Figure 4.** Effect of the source jamming-to-signal power ratio (J/S) on (a) the mean joint worst-case SINR and (b) the empirical reception success rate at a $0$-dB SINR threshold.

![](Figures/fig_5_jsr_sweep.pdf)

**Figure 5.** Empirical cumulative distribution functions of (a) the audited joint worst-case SINR and (b) the design time per channel realization. All-Frequency-SQP is the solver used for the Full-Frequency Robust MA benchmark.

![](Figures/fig_6_cafo_ablation_cdf.pdf)

Fig. 4(a) shows the mean joint worst-case SINR versus source J/S. As the J/S increases, the SINR decreases for all schemes, while CAFO consistently achieves performance close to Full-Frequency Robust MA. At a J/S of $15$ dB, CAFO and Center-MA-Robust achieve SINRs of approximately $3.4$ and $1.4$ dB, respectively. At $20$ dB, the corresponding SINRs decrease to approximately $1.4$ and $-1.8$ dB, while Full-Frequency Robust MA achieves approximately $1.8$ dB. The $3.2$-dB SINR gain of CAFO over Center-MA-Robust demonstrates the benefit of full-band antenna position optimization under strong jamming.

Fig. 4(b) shows the reception success rate versus source J/S. At a J/S of $15$ dB, Center-MA-Robust, Full-Frequency Robust MA, and CAFO achieve a $100\%$ success rate. At $20$ dB, both full-band schemes maintain a $100\%$ success rate, whereas none of the other four schemes meets the $0$-dB SINR threshold in any tested channel realization. When the J/S increases to $25$ dB, the mean joint worst-case SINRs of both full-band schemes decrease to approximately $-2.4$ dB, resulting in zero reception success rates. Among the tested J/S values, both CAFO and Full-Frequency Robust MA maintain successful reception in all channel realizations up to $20$ dB, which is $5$ dB higher than that of Center-MA-Robust.

### Ablation Study and Computational Cost

Fig. 5(a) compares the distributions of the joint worst-case SINR for the four methods over the tested channel realizations. The median SINRs of All-Frequency-SQP and CAFO are approximately $2.03$ and $1.99$ dB, respectively. The full-band reception performance is determined by the worst-case frequency. These results indicate that concentrating accurate inner solves on potential bottleneck frequencies can achieve reception performance close to the full-frequency baseline under the tested conditions. The difference between the two methods mainly lies in the SINR margin. For example, CAFO has a slightly higher proportion of channel realizations with a joint worst-case SINR below $1.5$ dB. Nevertheless, both methods meet the $0$-dB reception threshold in all tested channel realizations.

Fig. 5(b) shows the computational savings of the two mechanisms in antenna position optimization. Frequency screening reduces the number of frequencies that require accurate inner solves at each position update. This reduces the median design time from $8.3$ to $4.9$ s. The bound-based position update uses available bounds to determine whether a trial position satisfies the descent condition. This mechanism alone reduces the median design time to $4.2$ s. CAFO combines both mechanisms and further reduces the median design time to $2.9$ s. This result shows that frequency screening provides additional computational savings beyond those achieved by the bound-based position update alone. Compared with All-Frequency-SQP, CAFO reduces the median design time by approximately $65\%$. The corresponding loss in the median joint worst-case SINR is only $0.04$ dB.

## Conclusion

This paper investigated wideband reception with MAs under bounded estimation errors in the DOAs of the jamming paths. We used a wideband multipath channel model that accounts for path delays and spatial phases. The model captures how the jamming channel response varies with frequency, receive antenna positions, and path DOAs. Based on this model, we developed a method to jointly design the antenna positions shared across the band and the per-frequency receive combining weights.Simulation results show that, with robust combining, optimizing the positions of the MAs yields a higher mean worst-case output SINR than using a fixed array. Explicitly accounting for DOA uncertainty mitigates the performance degradation observed when the design relies solely on nominal DOAs. For a movable array, optimizing the antenna positions across the full band further improves the worst-case output SINR compared with center-frequency position optimization. The proposed CAFO algorithm reduces the number of combining subproblems that require high-accuracy solutions during the position search. It achieves a worst-case output SINR comparable to that of all-frequency sequential quadratic programming with a shorter design time. Future work could extend the proposed MA-aided wideband anti-jamming framework to satellite links and multiuser uplinks by investigating joint antenna positioning and receive combining in the presence of multiple interferers and uncertainty in the distribution of desired-signal DOAs.

## Appendices

## Appendix A

For any fixed feasible MA geometry $\boldsymbol{P}$, define

$$
G_k(\boldsymbol{w}_k;\boldsymbol{P})
    =
    \max_{1\le i\le N_d}
    J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k).
\tag{40}
$$

According to (15),

$$
v_k(\boldsymbol{P})
    =
    \min_{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})}
    G_k(\boldsymbol{w}_k;\boldsymbol{P}).
\tag{41}
$$

For any feasible collection $\{\boldsymbol{w}_k\}_{k=1}^{K}$, we have $G_k(\boldsymbol{w}_k;\boldsymbol{P})\ge v_k(\boldsymbol{P})$ for every $k$. Consequently,

$$
\begin{aligned}
    &\min_{\{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})\}}
    \max_k G_k(\boldsymbol{w}_k;\boldsymbol{P})\\
    &\qquad\ge
    \max_k v_k(\boldsymbol{P}).
\end{aligned}
\tag{42}
$$

Conversely, let $\boldsymbol{w}_k^\star\in \arg\min_{\boldsymbol{w}_k\in\mathcal W_k(\boldsymbol{P})} G_k(\boldsymbol{w}_k;\boldsymbol{P})$ denote an optimal combining vector for frequency $f_k$. Such a minimizer exists since $\boldsymbol{h}_{s,k}(\boldsymbol{P})\neq\boldsymbol 0$ and the noise covariance is positive definite.

Since the combining constraints are independent across frequency samples, the joint feasible set satisfies

$$
\mathcal W(\boldsymbol{P})
    =
    \prod_{k=1}^{K}\mathcal W_k(\boldsymbol{P}).
\tag{43}
$$

Therefore, the collection $\{\boldsymbol{w}_k^\star\}_{k=1}^{K}$ is jointly feasible, yielding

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

Combining (42) and (44) establishes (16).

## Appendix B

For any fixed feasible MA geometry $\boldsymbol{P}$ and frequency $f_k$, consider the epigraph formulation in (17). Since $\boldsymbol{R}_{k,i}(\boldsymbol{P})\succ\boldsymbol 0$, the problem is convex. Moreover, for $\boldsymbol{h}_{s,k}(\boldsymbol{P})\neq\boldsymbol 0$, choosing $\boldsymbol{w}_{k,0}= \boldsymbol{h}_{s,k}(\boldsymbol{P})/ \|\boldsymbol{h}_{s,k}(\boldsymbol{P})\|_2^2$ and $t_{k,0}> \max_i J_{k,i}(\boldsymbol{P},\boldsymbol{w}_{k,0})$ yields a strictly feasible point. Hence, Slater's condition holds.

For notational simplicity, the dependence on $\boldsymbol{P}$ is omitted in the following derivation. We introduce nonnegative multipliers $q_{k,i}\geq 0$ for the scenario constraints and retain the distortionless constraint in the feasible set. The resulting Lagrangian is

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

Minimization over $t_k\in\mathbb R$ yields a finite dual function only if $\sum_iq_{k,i}=1$. Together with $q_{k,i}\geq0$, this gives the simplex $\mathcal Q$ in (18). Consequently, for any $\boldsymbol{q}_k\in\mathcal Q$, the dual function is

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

Since $\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k) \succ\boldsymbol 0$, the Cauchy--Schwarz inequality gives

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

where $\boldsymbol{R}_k= \boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k)$. Equality is attained by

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

Therefore,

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

By convexity and Slater's condition, strong duality holds. Thus,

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

which establishes (21).

Finally, let $\boldsymbol{q}_k^\star$ and $\boldsymbol{w}_k^{\mathrm p}$ be optimal dual and primal solutions, respectively. By strong duality,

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

Hence, all inequalities hold with equality. Since $\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k^\star) \succ\boldsymbol 0$, the weighted combining problem has a unique minimizer, yielding

$$
\boldsymbol{w}_k^{\mathrm p}
=
\boldsymbol{w}_k(\boldsymbol{P},\boldsymbol{q}_k^\star)
\triangleq \boldsymbol{w}_k^\star.
\tag{52}
$$

Moreover, equality in (51), together with primal and dual feasibility, implies

$$
q_{k,i}^\star
\left[
J_{k,i}(\boldsymbol{P},\boldsymbol{w}_k^\star)
-v_k(\boldsymbol{P})
\right]=0,\quad\forall i.
\tag{53}
$$

The stationarity conditions follow from $\sum_iq_{k,i}^\star=1$ and

$$
\boldsymbol{R}_k(\boldsymbol{P},\boldsymbol{q}_k^\star)
\boldsymbol{w}_k^\star
=
v_k(\boldsymbol{P})\boldsymbol{h}_{s,k}(\boldsymbol{P}).
\tag{54}
$$

Thus, the recovered solution satisfies all KKT conditions and is globally optimal for the convex robust combining subproblem.

## Appendix C

This appendix establishes the mathematical properties of the two key mechanisms in CAFO for the finite-scenario robust optimization problem.

### Efficient Frequency Screening

**Proposition 1 :** For any feasible MA geometry $\boldsymbol{P}$, consider feasible dual variables $\bar{\boldsymbol{q}}_k\in\mathcal Q$ and receive combiners $\bar{\boldsymbol{w}}_k\in\mathcal W_k(\boldsymbol{P})$. Define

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

Any frequency satisfying $U_k(\boldsymbol{P})<\max_j L_j(\boldsymbol{P})$ cannot attain the full-band worst-case objective.

**Proof.** For any feasible $\bar{\boldsymbol{q}}_k$, weak duality yields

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

Primal feasibility further gives $v_k(\boldsymbol{P})\le U_k(\boldsymbol{P})$. Hence, if $U_k(\boldsymbol{P})<\max_jL_j(\boldsymbol{P})$, then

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

Therefore, frequency $k$ cannot be a full-band bottleneck at $\boldsymbol{P}$.

### Reliable Position Updates

**Proposition 2 :** Let $\boldsymbol{P}^{(t)}$ and $\boldsymbol{P}^+$ be feasible MA geometries, and define $L(\boldsymbol{P})=\max_kL_k(\boldsymbol{P})$ and $U(\boldsymbol{P})=\max_kU_k(\boldsymbol{P})$. For $\Delta_t>0$, $\alpha_t>0$, and $c_a\in(0,1)$, if

$$
U(\boldsymbol{P}^+)
\le L(\boldsymbol{P}^{(t)})
-c_a\alpha_t\Delta_t,
\tag{58}
$$

then

$$
V(\boldsymbol{P}^+)
\le V(\boldsymbol{P}^{(t)})
-c_a\alpha_t\Delta_t
<V(\boldsymbol{P}^{(t)}).
\tag{59}
$$

Furthermore, feasible receive combiners can be recovered without exact inner optimization.

**Proof.** From Proposition 1, $L(\boldsymbol{P})\le V(\boldsymbol{P})\le U(\boldsymbol{P})$. Consequently,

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

For a cached combiner $\widetilde{\boldsymbol{w}}_k$, a feasible combiner at $\boldsymbol{P}^+$ can be constructed as

$$
\bar{\boldsymbol{w}}_k^+
=
\frac{\widetilde{\boldsymbol{w}}_k}
{\boldsymbol{h}_{s,k}^{\mathrm H}(\boldsymbol{P}^+)
\widetilde{\boldsymbol{w}}_k},
\tag{61}
$$

provided that the denominator is nonzero. Otherwise, for $\boldsymbol{h}_{s,k}(\boldsymbol{P}^+)\neq\boldsymbol0$, choose $\bar{\boldsymbol{w}}_k^+ =\boldsymbol{h}_{s,k}(\boldsymbol{P}^+)/ \|\boldsymbol{h}_{s,k}(\boldsymbol{P}^+)\|_2^2$.

Both constructions satisfy $(\bar{\boldsymbol{w}}_k^+)^{\mathrm H} \boldsymbol{h}_{s,k}(\boldsymbol{P}^+)=1$. When the candidate upper bounds are constructed from these recovered combiners,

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

Thus, the recovered combiners satisfy the distortionless constraints and the certified full-band performance bound.

### Impact of Inexact Inner Optimization

Conventional full-frequency SQP evaluates trial geometries using numerically obtained receive combiners. When the inner solutions are feasible but inexact, the evaluated objectives can be expressed as

$$
\begin{aligned}
\widehat V_t
&=V(\boldsymbol{P}^{(t)})+e_t,\\
\widehat V_+
&=V(\boldsymbol{P}^+)+e_+,
\end{aligned}
\tag{63}
$$

where $e_t,e_+\ge0$ denote the inner optimization errors at the current and candidate geometries.

Substituting these expressions into the numerical Armijo condition yields

$$
\begin{aligned}
V(\boldsymbol{P}^+)-V(\boldsymbol{P}^{(t)})
\le -c_a\alpha_t\Delta_t+e_t-e_+.
\end{aligned}
\tag{64}
$$

Therefore, the numerical acceptance decision depends on the difference between the inner optimization errors. When $e_+>e_t$, the condition becomes more restrictive and may reject a trial satisfying the exact sufficient-decrease condition. Conversely, when $e_t>e_+$, numerical acceptance can be too permissive.

The certified condition in (58) guarantees sufficient decrease through valid primal--dual bounds without requiring exact inner solutions. Its conservatism is determined by the current lower-bound gap and the trial upper-bound gap. Selective refinement can tighten these bounds, but the certificate alone does not guarantee fewer rejected trials.
