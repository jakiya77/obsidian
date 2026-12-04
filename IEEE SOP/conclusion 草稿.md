本文研究了干扰路径到达角存在有界估计误差时的可移动天线辅助宽带接收,并采用包含路径时延与空间相位的宽带多径信道模型，刻画干扰信道响应随频率、接收阵元位置和路径到达角的变化。在此基础上，提出了全带共用阵元位置与逐频点接收合并权值的联合设计方法。

仿真结果表明，在采用鲁棒接收的条件下，优化可移动阵元的位置能够取得高于固定阵列的平均最坏输出信干噪比（SINR）。当干扰到达角存在估计误差时，显式考虑角度不确定性的鲁棒设计能够减轻仅依据标称角度设计所导致的性能下降。对于可移动阵列，基于全带响应选择阵元位置，相较于仅依据中心频点的位置设计，可进一步提高最坏输出 SINR。所提 CAFO 减少了位置搜索中高精度求解合并子问题的次数，以更短的设计时间获得了与全频点序列二次规划相近的最坏输出 SINR。

未来可将本文的可移动天线辅助宽带抗干扰接收框架拓展至卫星链路和多用户上行场景，研究多个干扰源共存且期望信号到达角的概率分布不确定时的阵元位置与接收合并权值联合设计。

This paper investigated wideband reception with MAs under bounded estimation errors in the DOAs of the jamming paths. We used a wideband multipath channel model that accounts for path delays and spatial phases. The model captures how the jamming channel response varies with frequency, receive antenna positions, and path DOAs. Based on this model, we developed a method to jointly design the antenna positions shared across the band and the per-frequency receive combining weights.Simulation results show that, with robust combining, optimizing the positions of the MAs yields a higher mean worst-case output SINR than using a fixed array.

Explicitly accounting for DOA uncertainty mitigates the performance degradation observed when the design relies solely on nominal DOAs. For a movable array, optimizing the antenna positions across the full band further improves the worst-case output SINR compared with center-frequency position optimization. The proposed CAFO algorithm reduces the number of combining subproblems that require high-accuracy solutions during the position search. It achieves a worst-case output SINR comparable to that of all-frequency sequential quadratic programming with a shorter design time.

Future work could extend the proposed MA-aided wideband anti-jamming framework to satellite links and multiuser uplinks by investigating joint antenna positioning and receive combining in the presence of multiple interferers and uncertainty in the distribution of desired-signal DOAs.