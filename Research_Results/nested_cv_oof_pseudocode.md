```
NESTED TEMPORAL OPTIMISATION AND FORWARD-ONLY OOF STACKING (both configurations)

for each partition P in {Fold1..FoldK (outer evaluation), FinalHoldout (after model selection)}:
    D_train <- samples whose label GHI(s+h) is available (s+h+d) at least E hours before start(test_P)
    F_P     <- feature selection fitted on D_train only (variance, MI, |r|, RF-SHAP, permutation)
    for each base learner f in BASE(config):                      # BASE(C1) = {BiLSTM, BiGRU, TCN}
        theta_f <- Optuna-TPE( mean RMSE over forward-only inner folds of D_train )   # BASE(C2) = C1 + {XGB, LGBM, CatBoost}
    warm-up W, blocks B_1..B_K <- chronological partition of D_train
    for k in 1..K:
        H_k <- {s in D_train : label of s available <= start(B_k) - E}
        for f in BASE(config): OOF[f][B_k] <- f(theta_f).fit(H_k).predict(B_k)     # scalers fitted on H_k only
    for f in BASE(config): TEST[f] <- f(theta_f).fit(D_train).predict(test_P)
    M_train <- [X_tab[B_1..B_K, F_P] | OOF]      (W excluded: no prior history)
    M_test  <- [X_tab[test_P, F_P]  | TEST]       identical columns and order
    for each meta-learner g in META(config):      # META(C1) = {XGB, LGBM, CatBoost}; META(C2) = {RF, ET}
        phi_g <- Optuna-TPE( mean RMSE over forward-only splits of M_train rows )
        yhat_g(test_P) <- g(phi_g).fit(M_train).predict(M_test)
model selection: lowest pooled outer-fold MAE -> written to disk -> holdout unlocked -> FinalHoldout partition run once
```
