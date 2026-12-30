# Eliminating Train/Inference Encoding Skew in FraudLens

- **Date:** 2026-12-30
- **Category:** Production ML
- **Source Repo:** [MahdiHbb1/fraud-app-project](https://github.com/MahdiHbb1/fraud-app-project)

## Context

FraudLens is a Streamlit and scikit-learn transaction screening dashboard deployed for **BMT Insan Mandiri** financial cooperative. During production testing on uploaded CSV and Excel sheets, predictions degraded severely even though the serialized models had been trained on clean tabular features.

## Root Causes

1. **Label encoding skew:** Inference code used a custom mapping that did not match scikit-learn's alphabetical `LabelEncoder` order learned during training.
2. **Mixed display and model state:** Transforming human-readable transaction columns in place corrupted audit tables and risked passing dirty text directly into numeric scaling.
3. **Missing balance-discrepancy features:** Real-world uploads did not contain the engineered `errorBalanceOrig` and `errorBalanceDest` signals expected by the models.

## Engineering Fixes

1. **Display View vs. Model View isolation:** Uploaded files are preserved verbatim in `st.session_state['df_display']` for audit tables and CSV export, while `clean_and_prepare_data()` creates a separate numerical copy (`df_model`) solely for inference.
2. **Alphabetical encoding parity:** Transaction types are normalized (uppercase + stripped) and mapped strictly in scikit-learn alphabetical order (`CASH_IN=0`, `CASH_OUT=1`, `DEBIT=2`, `PAYMENT=3`, `TRANSFER=4`), with unknown values safely falling back to `3`.
3. **Deterministic feature engineering:** Computes `errorBalanceOrig = newbalanceOrig + amount - oldbalanceOrg` and `errorBalanceDest = oldbalanceDest + amount - newbalanceDest`, then aligns features to the fixed order `step`, `type`, `amount`, `oldbalanceOrg`, `newbalanceOrig`, `newbalanceDest`, `oldbalanceDest`, `errorBalanceOrig`, `errorBalanceDest`.
4. **Tiered risk thresholds:** `calculate_risk_score()` maps probabilities into `CRITICAL` (`>= 0.90`), `HIGH` (`>= 0.70`), `MEDIUM` (`>= 0.50`), `LOW` (`>= 0.30`), and `MINIMAL` (`< 0.30`).
5. **Reproducible packaging & CI:** The 9 serialized `.pkl` artifacts (Random Forest, Decision Tree, scaler, encoders, and metadata) are tracked via Git LFS (`.gitattributes`). Automated pytest checks load `clean_and_prepare_data` and `calculate_risk_score` via Python's `ast` module so preprocessing and boundary tests run in CI without booting Streamlit.

## Key Takeaway

Most production ML failures happen at data boundaries rather than model architecture. Keeping raw audit views separate from model matrices and verifying encoder parity with unit tests eliminates silent prediction skew before transactions reach human reviewers.
