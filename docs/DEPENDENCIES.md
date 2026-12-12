# Dependency Record

`requirements-colab.txt` records the package versions captured for the Colab
workflow. It is an environment snapshot, not a fully validated lock file.

The notebook also relies on Google Colab/Drive modules and saved Google Drive
artefacts. The serialized Logistic Regression and XGBoost models may be sensitive
to scikit-learn and XGBoost version changes.

A clean-runtime, end-to-end reproduction has not been established. Do not interpret
successful loading of a saved model or reproduction of one metric table as proof
that every experiment can be rerun from scratch.
