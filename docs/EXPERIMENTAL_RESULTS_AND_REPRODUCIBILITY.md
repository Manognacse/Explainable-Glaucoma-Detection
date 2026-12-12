# Experimental Results and Reproducibility

## Scope

This repository documents the supplied academic report and the associated saved
research artefacts for RIM-ONE DL. The report covers:

- six handcrafted optic-disc/optic-cup geometric features;
- Logistic Regression baseline and nested cross-validation;
- held-out classification at threshold 0.48;
- SHAP explanation and cup-mask erosion/dilation stability analysis;
- unconstrained and monotonic XGBoost comparison;
- U-Net optic-disc/optic-cup segmentation and downstream classification;
- referral/selective prediction;
- split conformal prediction;
- development-versus-held-out feature-distribution analysis.

## Dataset partitions

The report states 485 images in RIM-ONE DL:
- Development: 311 images (195 normal, 116 glaucoma).
- Held-out test: 174 images (118 normal, 56 glaucoma).

The report describes the held-out partition as coming from a different data-capture
source within RIM-ONE DL. It is not an independent external-dataset evaluation.
Patient overlap could not be verified, as stated in the report.

Raw images and reference masks are not redistributed in this repository.

## Main classifier result

The six-feature Logistic Regression model uses median imputation, standardisation,
class-weight balancing, up to 2,000 iterations, and random seed 42. The held-out
threshold is 0.48.

Held-out results (174 images):
- Accuracy: 83.91%
- Precision: 70.00%
- Glaucoma sensitivity: 87.50%
- Normal specificity: 82.20%
- Balanced accuracy / macro recall: 84.85%
- F1-score: 77.78%
- ROC-AUC: 92.75%
- Confusion matrix (rows: actual normal/glaucoma; columns: predicted normal/glaucoma):
  `[[97, 21], [7, 49]]`

The corresponding predictions, metrics, and confidence-interval tables are in
`results/classification/`.

## Other report results

- Baseline 5-fold CV and nested CV are recorded separately in
  `results/classification/`; their protocols must not be conflated with the
  held-out test.
- Cup-mask perturbation and SHAP stability outputs are in
  `results/explainability_stability/`. The report describes these analyses on the
  174 held-out images using four 3x3 cup-mask erosion/dilation conditions.
- U-Net validation threshold analysis is in `results/segmentation/`. The report's
  cup Dice value of approximately 0.713 corresponds to cup threshold 0.45; the
  separate validation metrics file records the default 0.50 threshold and should
  not be confused with the selected 0.45 result.
- The report compares the expert-mask classifier with the U-Net-predicted-mask
  classifier using different decision thresholds (0.48 and 0.33 respectively).
- Referral and conformal results are in `results/reliability_shift/`. The report
  identifies the referral analysis as exploratory and reports conformal under-
  coverage relative to the 90% target.
- Feature-shift results compare partitions within RIM-ONE DL; they do not establish
  external generalisation to other datasets or hospitals.

## Reproduction status and limitations

The notebook preserves code and saved outputs from the research workflow. It uses
Google Colab and Google Drive paths and expects the RIM-ONE DL images, reference
masks, and saved intermediate artefacts to be available at the paths configured in
the cells.

The complete notebook has not been verified as a clean-runtime, end-to-end
`Run All` workflow. Some cells depend on intermediate CSV files, previously
trained model artefacts, and Drive contents. Do not assume every cell can run
independently or in arbitrary order.

The saved Logistic Regression and XGBoost objects are serialized Python models.
Their compatibility depends on package versions; use the documented Colab
dependency snapshot and treat loading across different scikit-learn/XGBoost
versions cautiously.

These are research results, not clinical validation or a medical device.
