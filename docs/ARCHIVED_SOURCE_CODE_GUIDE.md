# Source Code Guide

## Official project title

Explainable Glaucoma Detection Using Handcrafted Retinal Features and Machine Learning.

## Notebook versions

- `notebooks/01_complete_research_workbook.ipynb`: separately supplied 691-cell
  Colab notebook; selected as the main research workbook because it contains the
  earlier 202-cell snapshot's cells plus substantial later analysis and audit work.
- `notebooks/02_earlier_experiment_snapshot.ipynb`: 202-cell notebook retained as
  an earlier snapshot for traceability.
- `src/complete_research_workbook_export.py`: supplied Python export of the
  notebook workflow. The original Colab notebook URL was removed from its header.

The cell comparison found that 201 of the 202 earlier notebook cells also appear
in the larger notebook. This is a content comparison, not a clean-runtime execution
test.

## Main feature columns

- `vertical_cdr`
- `horizontal_cdr`
- `disc_fill_ratio`
- `cup_fill_ratio`
- `centroid_offset_x`
- `centroid_offset_y`

The monotonic boosting comparison additionally uses `area_ratio`.

## Key evaluation artefacts

- Main held-out Logistic Regression metrics:
  `results/classification/rim_one_heldout_test_metrics_threshold048.csv`
- Held-out predictions:
  `results/classification/rim_one_heldout_test_predictions_threshold048.csv`
- Confidence intervals:
  `results/classification/rim_one_heldout_confidence_intervals.csv`
- U-Net validation threshold analysis:
  `results/segmentation/rim_one_unet_validation_threshold_summary_corrected.csv`
- U-Net-predicted test features:
  `results/segmentation/rim_one_unet_predicted_test_features_threshold045_corrected.csv`
- SHAP and perturbation details:
  `results/explainability_stability/`
- Referral, conformal, and feature-shift results:
  `results/reliability_shift/`

## Important execution note

The notebook is a research record, not a guaranteed one-click application. It
mounts Google Drive and uses project-specific paths and intermediate files.
Review the cell order, file dependencies, and saved outputs before rerunning.
The full end-to-end workflow has not been independently verified in a fresh
Colab runtime.
