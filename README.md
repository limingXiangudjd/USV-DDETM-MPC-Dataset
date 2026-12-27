# USV Parameter-Separated D-DETM-MPC — Experiment Dataset / 实验数据集

> Dataset for: *"Parameter-Separated Dynamic Event-Triggered MPC for Unmanned Surface Vehicles: Quantifying the Continuous-to-Discrete Safeguard Loss"* (Li Mingxiang, Dalian Maritime University)
>
> **DATA ONLY — 本仓库只包含实验数据，不含任何代码。** 实现代码（MATLAB/Simulink 模型与脚本）
> 在代码仓库 [USV-Gain-Separated-DET-MPC](https://github.com/limingXiangudjd/USV-Gain-Separated-DET-MPC)，
> 查看权限需向作者申请：**limingxiang@dlmu.edu.cn**。
> **This repository hosts experiment data only.** The implementation code (MATLAB/Simulink models
> and scripts) lives in the implementation repository above. Viewing that code requires the author's
> authorization (email limingxiang@dlmu.edu.cn with your purpose; access is granted as a
> repository collaborator).
>
> **Code usage restriction**: the code repository carries NO open-source license and all
> rights are reserved. Without the author's prior written permission, the code may not be used
> to publish academic papers or theses, nor for other academic experiments or benchmarks.
>
> **代码使用限制（中文）**：上述私有代码仓库未授予任何开源许可证，保留全部权利。
> **未经作者本人书面许可，不得使用该代码发表学术论文、学位论文或会议文章，
> 亦不得将其用于其他学术实验、评测或教学；如需引用/复现/扩展，请先邮件获得书面许可。**

## Archive and evidence / 数据与证据

The 88 MAT and six CSV files in the original archive are unchanged. See the [reproduction guide](README_REPRODUCTION.md) for the coverage of repeated runs.

原始数值文件保留。请勿把 05 的 `qp_fail` 默认零解释为求解成功。原始求解器状态全部缺失。03 的同名字段包含休眠拍，不能用于估算失败率。详见[复现说明](README_REPRODUCTION.md)。

| Group | Record |
|---|---|
| 01 | C1–C6 map to script cases 1, 2, 3, 5, 6, 7. C7 uses a separate static configuration. |
| 02 / 03 | C1 scalar trace and sampling-period study |
| 04 | Historical variants. V2 resets before the decision and V3 after a successful solve. |
| 05 / 06 | Shared-model parameter changes, 300 and 200 settings |
| 07 | 343-point tuning grid |
| 08 / 09 | Ten seeds × 200 trials with fixed normalization, and a separate trial-normalized sensitivity proxy |
| 10 / 11 | Thrust and yaw-moment command spectra, and command variation |
| 12 | UKF tuning and covariance conditioning |
| 13 / 13b | Sequential and separate WAM-V sessions |

Run `md5sum -c manifest_paperdata.md5` from this directory. The manifest covers the 94 numeric files and the reproduction guide. Its documentation checksum changes when that guide changes. Commit `4533db3` preserves the earlier version.

## 引用 / Citation

如使用本数据集，请引用上述论文并注明数据集仓库。商用或再分发请联系作者。
If you use this dataset, please cite the paper above and this repository. Contact the author for
commercial use or redistribution.

© 2026 Li Mingxiang, Dalian Maritime University. All rights reserved.
