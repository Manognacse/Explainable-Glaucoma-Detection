# Model Artefacts

- `expert_mask_logistic_regression.joblib` is a dictionary bundle containing the
  fitted six-feature Logistic Regression pipeline, the feature-name list, and the
  held-out decision threshold (0.48).
- `unet_predicted_feature_logistic_pipeline.joblib` is the fitted Logistic
  Regression pipeline used for the U-Net-predicted-feature experiment.
- `monotonic_xgboost_comparison.pkl` is the fitted monotonic XGBoost comparison
  model using seven inputs (including area ratio).

The large U-Net segmentation checkpoint is not included in this initial public
package. It was present in the supplied research archive but should be distributed
separately, after checking dataset/model redistribution conditions and choosing an
appropriate large-file hosting method.

These are research artefacts, not clinical software. Serialized Python models can
be version-sensitive. The Logistic Regression objects were saved with scikit-learn
1.6.1; loading them under other scikit-learn versions may produce compatibility
warnings or changed behaviour. Use compatible package versions and validate
predictions before relying on them.
