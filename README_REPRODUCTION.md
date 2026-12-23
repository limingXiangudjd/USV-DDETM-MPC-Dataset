# Reproduction guide / 复现范围

The version suffix identifies an archive round. It does not identify a treatment. The V0–V3 names inside group 04 identify treatments.

- The 94 original numeric files are unchanged from `4533db3`. Across the selected comparable fields, excluding timing metadata such as `wall_sec` and `total_time`, the largest absolute difference observed was 4.55e-13. Static ETM showed up to 1.14e-13 and independent WAM-V run 1 up to 4.55e-13. The three CSV exports are byte-identical within each of 05 and 08. Historical 182-check and 19-group summaries refer to an earlier document and scope.
- Dedicated static ETM results exist for V1 and V3. Seven common metrics can also be compared with `R.V2_P2only` in `04_cf2x2_V2.mat`. That branch resets before the decision. Group 04 has V2–V4. Group 12 has condition-number time series for V2 and V3.
- Group 03 `qp_fail` counts samples with a low success flag, including idle samples. The legacy `hildreth_iter_*` fields summarize cumulative call counts. Neither is a solver diagnostic. Group 01 C4 emulates a UKF bypass via a near-zero measurement covariance while retaining the filter structure.
- In group 05, CSV `seed` is the one-based row i. Use r = 1 + mod(i−1,100) and sensor seeds r, r+1000 and r+2000. Group 05 scales mass, yaw inertia and the three diagonal linear damping coefficients together. Group 06 has structured perturbations and only grouped results here. Both shared the varied structure across plant and model-dependent blocks. Gaussian standard deviations do not bound the draws.
- All original group 05 `all_qp_missing` entries are 1. Ignore `qp_fail`. The five historical performance metrics start at MATLAB index 400 (19.95 s). Steady call counts use 401–4239 (20 s onward). Full-trajectory diagnostics use all 4,239 samples.
- For group 08 (seeds 100–109, 200 runs each), divide the absolute heading RMSE departure from the nominal group 05 mean by the nominal mean of hypot(RMSE_x,RMSE_y). Group 09 divides by each trial's hypot(RMSE_x,RMSE_y) + 1e-9 m. Units are degrees per metre. Use the stored group 09 bootstrap for the paper interval.
- WAM-V uses a fixed threshold. The 413 versus 443 comparison uses N1. The 29 skipped updates out of 442 refer to P alone. Trials in 13b use a different session protocol.

复现以同一条件的可比数值字段为准。三个轮次复用试验设计和种子，独立试验数不乘三。
