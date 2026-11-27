## Revised Section 6.6 — Statistical comparison of the five stacked models (auto-generated from this run)

Forecast errors of the five optimised stacks were compared on identical, timestamp-aligned hours: 10968 outer-fold test hours (3 expanding-window folds) and 4940 hours of the untouched final holdout. Differences are model A minus model B (negative = A better). 95% confidence intervals come from a circular moving-block bootstrap (24-h blocks, 2000 replicates, resampled within each test window); Diebold-Mariano tests used absolute and squared loss with a Newey-West HAC variance (24 lags) and the Harvey-Leybourne-Newbold correction; p-values were Holm-Bonferroni adjusted within each family of 10 comparisons.

- DL_LGBM vs DL_CatBoost: Delta MAE = -2.45 W/m2 (-20.4%), 95% CI [-2.77, -2.17]; Delta RMSE = -2.91 W/m2; Holm-adjusted DM p = < 0.001 -> evidence of a difference in MAE.
- DL_XGB vs DL_CatBoost: Delta MAE = -2.23 W/m2 (-18.5%), 95% CI [-2.51, -1.97]; Delta RMSE = -2.69 W/m2; Holm-adjusted DM p = < 0.001 -> evidence of a difference in MAE.
- DL_LGBM vs Mix_RF: Delta MAE = +0.12 W/m2 (+1.3%), 95% CI [-0.07, +0.30]; Delta RMSE = -0.40 W/m2; Holm-adjusted DM p = 0.205 -> insufficient evidence to conclude a difference in MAE (this does not establish equivalence).
- DL_XGB vs DL_LGBM: Delta MAE = +0.22 W/m2 (+2.3%), 95% CI [+0.06, +0.39]; Delta RMSE = +0.22 W/m2; Holm-adjusted DM p = 0.016 -> evidence of a difference in MAE.
- DL_XGB vs Mix_RF: Delta MAE = +0.34 W/m2 (+3.6%), 95% CI [+0.12, +0.55]; Delta RMSE = -0.18 W/m2; Holm-adjusted DM p = 0.007 -> evidence of a difference in MAE.
- Mix_RF vs Mix_ET: Delta MAE = +0.65 W/m2 (+7.4%), 95% CI [+0.54, +0.77]; Delta RMSE = +0.93 W/m2; Holm-adjusted DM p = < 0.001 -> evidence of a difference in MAE.
- DL_LGBM vs Mix_ET: Delta MAE = +0.77 W/m2 (+8.8%), 95% CI [+0.62, +0.91]; Delta RMSE = +0.53 W/m2; Holm-adjusted DM p = < 0.001 -> evidence of a difference in MAE.
- DL_XGB vs Mix_ET: Delta MAE = +0.99 W/m2 (+11.3%), 95% CI [+0.79, +1.19]; Delta RMSE = +0.75 W/m2; Holm-adjusted DM p = < 0.001 -> evidence of a difference in MAE.
- DL_CatBoost vs Mix_RF: Delta MAE = +2.57 W/m2 (+27.2%), 95% CI [+2.31, +2.85]; Delta RMSE = +2.51 W/m2; Holm-adjusted DM p = < 0.001 -> evidence of a difference in MAE.
- DL_CatBoost vs Mix_ET: Delta MAE = +3.22 W/m2 (+36.7%), 95% CI [+2.96, +3.51]; Delta RMSE = +3.44 W/m2; Holm-adjusted DM p = < 0.001 -> evidence of a difference in MAE.

Interpretation rules applied: a non-significant result is reported as insufficient evidence to reject the null hypothesis, never as statistical equivalence or a shared performance tier. The previously reported Mix_ET vs DL_CatBoost p = 0.185 (paired t-test, N = 3 seeds) is withdrawn as evidence of equivalence: it only indicated insufficient evidence to reject equal mean R2, and three seed runs on largely overlapping data measure training variability rather than generalisation. Seed variability is reported separately (Table: variability_decomposition.csv). Per-fold differences are descriptive; the folds are dependent and were not treated as independent samples.

Optimised vs Unoptimised (aligned outer-fold forecasts, Holm over five stacks):
- DL_XGB: Delta MAE (Opt - Unopt) = -2.52 W/m2 (-20.5%), 95% CI [-2.86, -2.16], Holm DM p = < 0.001.
- DL_LGBM: Delta MAE (Opt - Unopt) = -2.73 W/m2 (-22.2%), 95% CI [-3.05, -2.43], Holm DM p = < 0.001.
- DL_CatBoost: Delta MAE (Opt - Unopt) = -2.96 W/m2 (-19.8%), 95% CI [-3.33, -2.59], Holm DM p = < 0.001.
- Mix_RF: Delta MAE (Opt - Unopt) = -1.82 W/m2 (-16.2%), 95% CI [-2.10, -1.56], Holm DM p = < 0.001.
- Mix_ET: Delta MAE (Opt - Unopt) = -2.25 W/m2 (-20.4%), 95% CI [-2.52, -2.00], Holm DM p = < 0.001.