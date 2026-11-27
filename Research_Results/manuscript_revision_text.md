# Draft revision text generated from run FULL (2026-11-26)
> Numbers below are computed by this notebook. 

## Section 4 — Forecast definition (new)
The task is one-hour-ahead forecasting of hourly all-sky global horizontal irradiance (GHI, W/m²) for Riyadh. For an issue label t, the forecast is issued when the hourly
interval labelled t closes; the latest observation used is labelled r = t − d (d = 0 h, assumed). Sequence learners receive X_t = [z_(r−23), …, z_r] ∈ R^(24×12),
the target is y_t = GHI_(t+1). Timestamps are treated as local time (Asia/Riyadh local standard time, UTC+03:00 (assumed; no DST)) with the label marking the start of the hourly averaging interval
(assumption; the mean diurnal centroid is most consistent with "Local time UTC+3, interval_start (label = start of hourly mean)"). The target was released on a global min–max scale whose minimum is the NASA POWER fill value
−999; it was converted back to W/m² (GHI = -999 + y·2107.82); 219 fill hours were treated as missing and samples whose target or look-back window
contained a missing hour were excluded (no imputation, no padding). The original design used same-hour observed weather to estimate same-hour irradiance and is therefore
re-labelled as estimation; all experiments reported here are true forecasts using only information available at the issue time (predictor-availability table).

## Sections 5.2–5.4 — Chronological evaluation (replaces the random 80:20 holdouts)
The last 20% of issue times (06 Jan 2024–30 Jul 2024, n = 4940) form an untouched future holdout. The development period
was evaluated with 3 expanding-window outer folds with non-overlapping test windows (Fold1: train 06 Oct 2021–04 Oct 2022 (n = 8714), test 06 Oct 2022–06 Mar 2023 (n = 3648); Fold2: train 06 Oct 2021–05 Mar 2023 (n = 12362), test 07 Mar 2023–05 Aug 2023 (n = 3648); Fold3: train 06 Oct 2021–04 Aug 2023 (n = 16010), test 06 Aug 2023–05 Jan 2024 (n = 3672)). A 24-h embargo separates the last usable training label from
each evaluation window. All learned preprocessing (scalers, feature selection), hyperparameter tuning (Optuna TPE, 3 forward-only inner folds, objective =
mean inner-fold RMSE) and stacking (forward-only OOF with 3 blocks after a 40% warm-up) were fitted
inside each training history. All five stacks used identical folds, features and evaluation hours. The model with the lowest pooled outer-fold MAE (Mix_ET) was
selected before the holdout was unlocked.

| Model | Outer MAE | Outer RMSE | Outer R² | Holdout MAE | Holdout RMSE | Holdout R² |
|---|---|---|---|---|---|---|
| DL_XGB | 9.78 | 22.05 | 0.9954 | 10.00 | 23.89 | 0.9953 |
| DL_LGBM | 9.55 | 21.83 | 0.9955 | 10.33 | 24.21 | 0.9952 |
| DL_CatBoost | 12.00 | 24.74 | 0.9942 | 10.82 | 24.19 | 0.9952 |
| Mix_RF | 9.43 | 22.23 | 0.9953 | 9.55 | 23.98 | 0.9953 |
| Mix_ET | 8.78 | 21.30 | 0.9957 | 9.40 | 23.65 | 0.9954 |
| Persistence | 69.67 | 108.67 | 0.8875 | 75.15 | 114.71 | 0.8920 |

(MAE/RMSE in W/m². Earlier random-split results are retained only as supplementary, explicitly limited evidence.)

## Section 6.5 — SHAP (revised)
In the original analysis the deep-learner (and, for Configuration 2, boosting-base) meta-features were included in the SHAP computation but removed from the plotted summaries;
the published plots were therefore partial. We now report TreeSHAP attributions over all meta-features of each fitted meta-learner (feature perturbation per model:
DL_XGB: tree_path_dependent (interventional unsupported: NotImplementedError); DL_LGBM: interventional; DL_CatBoost: tree_path_dependent (interventional rejected: additivity error 2.42e+02 W/m2); Mix_RF: interventional; Mix_ET: interventional; background of 100 development OOF rows, explanation sample of 1000 holdout rows, output in W/m²; additivity verified). Base-learner predictions
account for DL_XGB 91%, DL_LGBM 92%, DL_CatBoost 60%, Mix_RF 97%, Mix_ET 92% of total mean|SHAP|. Top-3 features: DL_XGB: TCN_pred, BiGRU_pred, BiLSTM_pred; DL_LGBM: TCN_pred, BiGRU_pred, BiLSTM_pred; DL_CatBoost: TCN_pred, BiGRU_pred, BiLSTM_pred; Mix_RF: TCN_pred, LGBM_pred, BiGRU_pred; Mix_ET: LGBM_pred, TCN_pred, XGBoost_pred.
Original-variable-only panels are labelled as partial displays. SHAP values describe model behaviour under correlated inputs; they are not causal effects or physical validation,
and we no longer describe them as "corrections beyond the deep-learning layer".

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
