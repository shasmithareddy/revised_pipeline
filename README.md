# An Explainable Optimized Dual-Configuration Stacked Ensemble Framework for Solar Irradiance Forecasting Using Deep Temporal Networks and Tree-Based Meta-Learners

## Overview

This research proposes an optimization-aware dual-architecture stacked ensemble framework for accurate and explainable one-hour-ahead solar irradiance forecasting in Riyadh, Saudi Arabia.

The study integrates deep temporal learning and tree-based machine learning to capture complex nonlinear relationships and temporal dependencies in meteorological data. Two complementary stacking architectures are developed and evaluated using chronological validation, leakage-controlled feature engineering, Optuna-based hyperparameter optimization, statistical testing, and SHAP explainability.

The proposed framework investigates five stacked configurations, with the optimized Extra Trees-based ensemble (Mix_ET) achieving the best overall predictive performance.

## Research Objectives

- Develop two complementary stacked ensemble architectures for short-term solar irradiance forecasting.
- Integrate deep temporal neural networks with gradient-boosting machine learning algorithms.
- Capture nonlinear meteorological relationships and historical temporal dependencies.
- Implement chronological validation and forward-only out-of-fold stacking to prevent temporal data leakage.
- Optimize model hyperparameters using Optuna and the Tree-structured Parzen Estimator (TPE).
- Compare proposed architectures against standalone models and persistence-based baselines.
- Evaluate model performance using statistical testing and multiple forecasting metrics.
- Improve model transparency through full-feature SHAP explainability analysis.

## Research Problem

Solar irradiance forecasting is challenging because of nonlinear atmospheric behavior, cloud variability, seasonal changes, temperature, humidity, wind speed, and other meteorological conditions.

Traditional machine learning models can capture nonlinear relationships but generally require manually engineered temporal features. Deep learning models can learn sequential dependencies but may involve greater computational complexity.

This research addresses these limitations by combining heterogeneous deep temporal learners and tree-based machine learning models within two distinct stacking architectures.

The objective is to develop a forecasting framework that balances predictive accuracy, temporal reliability, model diversity, and interpretability.

## Dataset Description

The research uses hourly solar radiation and meteorological observations for Riyadh, Saudi Arabia.

**Dataset characteristics:**

- Geographic location: Riyadh, Saudi Arabia
- Temporal resolution: Hourly
- Forecasting target: All-Sky Solar Radiation (Global Horizontal Irradiance)
- Timestamp column: `Datetime`
- Forecast horizon: One hour ahead
- Historical look-back window: 24 hours

The dataset undergoes timestamp verification, missing-value analysis, target reconstruction, feature engineering, and leakage auditing before model development.

The normalized solar radiation target is reconstructed into physical irradiance values measured in W/m². Missing target observations and invalid historical windows are excluded from the forecasting pipeline.

The final processed dataset contains 24,646 valid forecasting samples.

*Note: The original dataset should be obtained from its authorized source. Dataset redistribution is subject to the applicable data license and usage conditions.*

## Proposed Methodology

The proposed framework consists of the following stages:

### 1. Data Preprocessing and Temporal Auditing

- Timestamp parsing and chronological ordering.
- Duplicate and missing-hour detection.
- Missing-value and fill-value identification.
- Solar radiation target reconstruction.
- Forecast issue-time and predictor-availability verification.
- Temporal leakage auditing.

### 2. Feature Engineering

Domain-guided feature engineering is performed to capture the temporal and meteorological characteristics of solar irradiance.

The feature groups include:

- Historical solar irradiance observations.
- Lagged meteorological variables.
- Trailing statistical features.
- Air temperature and humidity.
- Wind speed and precipitation.
- Calendar-based temporal features.
- Solar-position and astronomical features.

Feature selection combines variance filtering, mutual information, Pearson correlation, Random Forest TreeSHAP, and permutation importance.

All learned preprocessing and feature-selection operations are fitted within the respective training partitions.

### 3. Deep Temporal Learning Models

Three deep learning architectures are implemented:

| Model | Description |
|---|---|
| BiLSTM | Bidirectional Long Short-Term Memory |
| BiGRU | Bidirectional Gated Recurrent Unit |
| TCN | Temporal Convolutional Network |

These models learn temporal dependencies from historical meteorological sequences.

The deep learning input tensor has the shape:

`(Samples, 24, 12)`

The bidirectional recurrent networks process only the supplied historical window, while the TCN employs causal convolutions.

### 4. Tree-Based Machine Learning Models

Three gradient-boosting algorithms are implemented:

- XGBoost
- LightGBM
- CatBoost

These models learn nonlinear relationships from engineered meteorological and temporal features.

## Dual-Configuration Stacked Ensemble Framework

Two fundamentally different stacking architectures are proposed.

### Configuration 1: Deep Learning → Boosting Meta-Learners

This architecture combines three deep temporal base learners with alternative gradient-boosting meta-learners.

**Base Learners:**
- BiLSTM
- BiGRU
- TCN

**Meta-Learners:**
- XGBoost
- LightGBM
- CatBoost

The resulting configurations are:

- DL_XGB
- DL_LGBM
- DL_CatBoost

The architecture investigates how different boosting-based meta-learners integrate predictions generated by heterogeneous deep temporal networks.

### Configuration 2: Mixed Machine Learning + Deep Learning → Tree Ensemble Meta-Learners

This architecture integrates deep learning and gradient-boosting models at the base-learning level.

**Base Learners:**
- BiLSTM
- BiGRU
- TCN
- XGBoost
- LightGBM
- CatBoost

**Meta-Learners:**
- Random Forest
- Extra Trees

The resulting configurations are:

- Mix_RF
- Mix_ET

This architecture combines sequential learning and feature-based learning through bagging-based meta-learners.

## Hyperparameter Optimization

Optuna is employed with the Tree-structured Parzen Estimator (TPE) sampler for hyperparameter optimization.

The optimization process includes:

- Forward-only chronological validation.
- RMSE-based optimization objective.
- Median pruning.
- Chronological early stopping for deep learning models.
- Training-partition-specific preprocessing.
- Separate optimization of base learners and meta-learners.

The search configuration uses 30 trials for BiLSTM, BiGRU, TCN, XGBoost, LightGBM, CatBoost, and boosting meta-learners, and 20 trials for Random Forest and Extra Trees.

## Chronological Validation and Leakage Prevention

The research employs a strictly chronological evaluation protocol rather than random train-test splitting.

The evaluation framework includes:

- Three expanding-window outer validation folds.
- A 24-hour temporal embargo.
- Forward-only out-of-fold prediction generation.
- Nested hyperparameter optimization.
- Independent future holdout evaluation.
- Identical evaluation periods across all five stacked configurations.

The final 20% of forecast issue times is reserved as an independent future holdout.

**Evaluation distribution:**

| Dataset Partition | Samples |
|---|---:|
| Development period | 19,706 |
| Pooled outer-fold evaluation | 10,968 |
| Independent future holdout | 4,940 |

The final holdout remains untouched during feature selection, hyperparameter optimization, and model selection.

## Baseline Models

The proposed stacked ensembles are compared against the following matched-protocol baselines:

- Persistence
- 24-hour Diurnal Persistence
- Smart Persistence based on Clear-Sky Index
- Month-Hour Climatology
- Simple Average of Six Tuned Base Learners

All baselines use the same forecast horizon, issue-time information, and evaluation periods.

## Evaluation Metrics

The framework evaluates forecasting performance using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)
- Weighted Absolute Percentage Error (WAPE)
- Mean Absolute Percentage Error (MAPE)
- Symmetric Mean Absolute Percentage Error (sMAPE)
- Normalized RMSE (nRMSE)
- Mean Bias Error (MBE)
- Daylight MAE
- RMSE Skill Score

Errors are reported in physical irradiance units (W/m²), wherever applicable.

MAPE is calculated using a 50 W/m² threshold to avoid unstable percentage errors near zero. Daylight MAE is evaluated using a 20 W/m² irradiance threshold.

## Statistical Analysis

Statistical reliability is investigated using:

- Circular moving-block bootstrap confidence intervals.
- Diebold–Mariano tests.
- Newey–West heteroskedasticity and autocorrelation-consistent variance estimation.
- Harvey–Leybourne–Newbold correction.
- Holm–Bonferroni multiple-comparison adjustment.
- Multi-seed training variability analysis.

The statistical evaluation considers temporal dependence in hourly observations and distinguishes training variability from independent generalization evidence.

## Explainability Using SHAP

SHAP (SHapley Additive exPlanations) is employed to interpret the behavior of the trained stacked ensemble models.

The analysis includes:

- Full-feature TreeSHAP analysis.
- Base-learner prediction contributions.
- Original meteorological feature contributions.
- Feature-group importance.
- Meta-feature correlation analysis.
- Model-wise SHAP comparisons.

The analysis considers all meta-features, including base-learner predictions and original selected predictors.

SHAP explanations describe how the fitted models use their inputs. They are not interpreted as causal relationships or physical validation of the learned forecasting behavior.

## Experimental Results

The optimized Extra Trees-based stacked ensemble (Mix_ET) achieved the best overall performance.

### Best Model: Mix_ET

| Metric | Chronological Outer Folds | Independent Holdout |
|---|---:|---:|
| MAE (W/m²) | 8.78 | 9.40 |
| RMSE (W/m²) | 21.30 | 23.65 |
| R² | 0.9957 | 0.9954 |
| WAPE | 3.68% | 3.49% |

### Key Findings

- Mix_ET achieved the lowest MAE and RMSE among the evaluated stacked configurations.
- The proposed framework demonstrated consistent performance across chronological evaluation periods.
- Mix_ET reduced MAE by 54.6% compared with smart persistence on the pooled outer folds.
- Mix_ET reduced MAE by 13.9% compared with the best standalone base learner, LightGBM.
- The stacking framework also improved upon the simple average of the six tuned base learners.
- Full-feature SHAP analysis showed that base-learner predictions contributed substantially to meta-learner decisions.

These results demonstrate the effectiveness of heterogeneous machine learning and deep learning integration for one-hour-ahead solar irradiance forecasting under the evaluated Riyadh dataset and forecasting assumptions.

## Repository Structure

```text
Solar-Irradiance-Forecasting/
│
├── README.md
│
├── Complete_Revised_Research_Pipeline.ipynb
│
├── Research_results
│
├── dataset.csv [approach 1 fe dataset]


## Technologies and Libraries

The implementation uses the following technologies and Python libraries:

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn
- TensorFlow / Keras
- XGBoost
- LightGBM
- CatBoost
- Optuna
- SHAP
- Matplotlib
- Seaborn

## How to Run the Project

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Navigate to the project directory.

```bash
cd Solar-Irradiance-Forecasting
```

3. Install the required Python libraries.

```bash
pip install numpy pandas scikit-learn tensorflow xgboost lightgbm catboost optuna shap matplotlib seaborn openpyxl
```

4. Place the authorized dataset in the expected location or update the dataset path in the notebook configuration.

5. Open the notebook:

```bash
jupyter notebook Complete_Revised_Research_Pipeline.ipynb
```

6. Execute the notebook sequentially, beginning with the first section.

7. Keep `RUN_MODE = "FULL"` for the complete research experiment. The optional `SMOKE` mode is intended only for a reduced pipeline check.

8. Examine the generated evaluation tables, figures, statistical outputs, and SHAP explanations.

**Note:** The complete experiment involves multiple deep learning models and Optuna optimization trials. A GPU-enabled environment is recommended to reduce training time. Actual execution time depends on available computational resources.

## Reproducibility

The research pipeline incorporates:

- Random seed configuration.
- Chronological data partitioning.
- Fold-specific feature selection.
- Nested hyperparameter optimization.
- Forward-only OOF stacking.
- Independent holdout evaluation.
- Model parameter exports.
- Statistical evaluation artifacts.
- SHAP analysis outputs.
- Validation checks and experiment configuration records.

For reproducibility, the dataset version, notebook, configuration, random seeds, software environment, and generated results should be preserved together.

## Limitations

- The experimental evaluation focuses on Riyadh, Saudi Arabia, and does not establish generalization across different climatic regions.
- The assumed zero-hour reporting delay could not be independently verified for every meteorological variable.
- The study focuses on deterministic one-hour-ahead forecasting rather than multi-horizon probabilistic forecasting.
- Zero-shot external validation indicated limited transferability to a separate diverse-region dataset.
- SHAP provides model-behavior explanations rather than causal or physical validation.
- Performance depends on the dataset, forecasting assumptions, and evaluation protocol.

## Future Work

Future extensions may include:

- Multi-horizon forecasting for 6-hour, 12-hour, and 24-hour intervals.
- Probabilistic and quantile-based solar irradiance prediction.
- Validation across coastal, humid, and temperate climatic regions.
- Location-specific model recalibration and transfer learning.
- Integration of real-time meteorological observations.
- Investigation of operational reporting delays.
- Further improvements in computational efficiency and deployment readiness.

## Research Citation

If you use this research, its methodology, or implementation, please cite the associated manuscript:

Shasmitha R, Piyush Kumar, Yamini B, Suresh Sankaranarayanan, Sharmila Banu Sheik Imam, and Abdul Rahaman Wahab Sait.

**"An Explainable Optimized Dual-Configuration Stacked Ensemble Framework for Solar Irradiance Forecasting Using Deep Temporal Networks and Tree-Based Meta-Learners."**

Add the final publication details and DOI when available.

## Acknowledgement

This research is associated with the Department of Networking and Communications, School of Computing, SRM Institute of Science and Technology, India, and the Department of Computer Science, College of Computer Sciences and Information Technology, King Faisal University, Saudi Arabia.

## License and Data Availability

An appropriate license should be added to the repository before redistribution or reuse.

The dataset should only be redistributed if permitted by its original source license and usage conditions. If redistribution is restricted, users should obtain the dataset through its authorized source.

---

**Keywords:** Solar Irradiance Forecasting, Global Horizontal Irradiance, Stacked Ensemble Learning, Hybrid Machine Learning, Deep Learning, BiLSTM, BiGRU, Temporal Convolutional Network, XGBoost, LightGBM, CatBoost, Random Forest, Extra Trees, Optuna, SHAP, Time-Series Forecasting, Renewable Energy.
