# Explainable Glaucoma Detection Using Handcrafted Retinal Features and Machine Learning

An interpretable machine-learning framework for glaucoma classification using retinal fundus images, optic-disc and optic-cup geometry, handcrafted features, and explainable AI.

## 1. Project Overview

Glaucoma is a progressive eye disease that damages the optic nerve and can lead to irreversible vision loss. Changes in the optic nerve head, particularly the relationship between the optic disc and optic cup, provide important structural information for glaucoma assessment.

This project investigates an explainable glaucoma detection pipeline that combines retinal structure segmentation, handcrafted geometric feature extraction, and machine-learning classification.

Beyond classification performance, the research also investigates how changes in optic-cup geometry influence model predictions and their explanations. Controlled erosion and dilation operations are used to study prediction stability and SHAP explanation stability.

**Official Project Title:** Explainable Glaucoma Detection Using Handcrafted Retinal Features and Machine Learning

## 2. Research Motivation and Problem Statement

Many deep-learning approaches learn complex representations directly from retinal images. Although these methods can achieve promising classification performance, interpreting the reasons behind individual predictions remains challenging.

Handcrafted geometric features provide a more transparent alternative because they represent measurable anatomical characteristics of the optic disc and optic cup.

However, these measurements depend on the accuracy and geometry of the segmented structures. Even small changes in optic-cup boundaries can affect cup-to-disc ratios and other geometric measurements, potentially changing the classifier's output.

This leads to an important research question:

**How do controlled changes in optic-cup geometry affect both the predictions and SHAP explanations of a glaucoma classifier based on handcrafted retinal features?**

## 3. Research Gap

The research is motivated by the following gaps:

- **Limited interpretability:** A classification score alone does not explain which anatomical measurements contribute to a prediction.
- **Prediction stability:** Conventional classification metrics do not describe how model probabilities and predicted classes change when optic-cup geometry is modified.
- **Explanation stability:** Generating a SHAP explanation for one input does not establish that the explanation remains consistent when the input measurements change.
- **Segmentation dependency:** Geometric features depend on optic-disc and optic-cup boundaries, making it important to investigate the effect of boundary changes on downstream predictions.
- **Joint evaluation:** Prediction stability and explanation stability are often considered separately. This research examines both under the same controlled perturbation conditions.

The central contribution is the joint investigation of prediction behaviour and explanation consistency under controlled optic-cup geometry changes.

## 4. Dataset

**Dataset:** RIM-ONE DL

- Total retinal fundus images: 485
- Development set: 311 images
  - Normal: 195
  - Glaucoma: 116
- Held-out test set: 174 images
  - Normal: 118
  - Glaucoma: 56

The dataset provides retinal fundus images and reference annotations used in the project's segmentation and geometric feature experiments.

## 5. Methodology

The project investigates the following major stages.

### 5.1 Optic Disc and Optic Cup Segmentation

A U-Net-based segmentation component is used to identify two important retinal structures:

- **Optic disc:** The larger anatomical region surrounding the optic nerve head.
- **Optic cup:** The smaller region located inside the optic disc.

The segmented structures provide the basis for calculating geometric measurements.

The saved segmentation evaluation reports mean Dice scores of approximately:

| Structure | Mean Dice |
|---|---:|
| Optic disc | 0.9170 |
| Optic cup | 0.6270 |

These segmentation figures should be interpreted separately from the reference-mask perturbation experiments described later.

### 5.2 Handcrafted Geometric Feature Extraction

Six handcrafted features are used to represent retinal anatomy:

1. **Vertical Cup-to-Disc Ratio (Vertical CDR):** Ratio between the vertical diameter of the optic cup and the optic disc.
2. **Horizontal Cup-to-Disc Ratio (Horizontal CDR):** Ratio between their horizontal diameters.
3. **Disc Fill Ratio:** Proportion of the disc region occupied by the relevant segmented area.
4. **Cup Fill Ratio:** A measure of the cup region's relative area.
5. **Horizontal Centroid Offset:** Horizontal displacement between the cup and disc centroids.
6. **Vertical Centroid Offset:** Vertical displacement between the cup and disc centroids.

These measurements convert segmented retinal structures into numerical features that can be inspected and interpreted by conventional machine-learning models.

### 5.3 Data Preprocessing

The Logistic Regression pipeline uses:

- Median imputation for missing feature values.
- Standardization of numerical features.
- Class balancing.
- A decision threshold of 0.48 for the reported held-out evaluation.

Preprocessing is performed as part of the model pipeline.

### 5.4 Machine-Learning Classification

The project evaluates conventional machine-learning classifiers using the handcrafted geometric features.

**Random Forest Baseline**

Random Forest is included as a baseline classifier to compare its performance with Logistic Regression.

Saved baseline cross-validation results:

| Metric | Random Forest |
|---|---:|
| Accuracy | 91.64% |
| Precision | 86.89% |
| Sensitivity | 91.38% |
| F1-score | 89.08% |
| ROC-AUC | 96.33% |

**Logistic Regression Baseline**

| Metric | Logistic Regression |
|---|---:|
| Accuracy | 90.68% |
| Precision | 84.80% |
| Sensitivity | 91.38% |
| F1-score | 87.97% |
| ROC-AUC | 97.33% |

These are baseline cross-validation results. They are not the held-out test results.

**Final Held-Out Classifier**

Logistic Regression is used for the reported held-out evaluation and the associated explanation-stability experiments.

## 6. Explainable Artificial Intelligence (XAI)

An important objective of this research is to make model predictions more interpretable.

The project uses explainability techniques to investigate how handcrafted retinal features contribute to classification decisions.

### SHAP (SHapley Additive exPlanations)

SHAP is used to estimate the contribution of individual features to a model prediction.

It helps examine:

- Which geometric features influence a prediction.
- The direction and magnitude of feature contributions.
- How feature attributions change when the input geometry is modified.

The research goes beyond generating explanations for unchanged inputs by examining whether those explanations remain similar under controlled perturbations.

## 7. Optic-Cup Erosion and Dilation Experiments

This is one of the important research components.

The optic cup boundary is modified using morphological operations:

- **Erosion:** Shrinks the optic-cup mask.
- **Dilation:** Expands the optic-cup mask.

Two levels of erosion and two levels of dilation are evaluated, producing four controlled perturbation conditions.

These operations simulate controlled changes in optic-cup geometry.

The modified masks are used to recalculate the handcrafted features and examine their effects on the classifier.

The experiment investigates:

1. Changes in extracted geometric features.
2. Changes in predicted glaucoma probabilities.
3. Changes in predicted classification decisions.
4. Changes in SHAP feature attributions.
5. Differences between weaker and stronger perturbations.

**Important experimental distinction:** The reported perturbation analysis uses reference segmentation masks. It studies sensitivity to synthetic changes in reference-mask geometry, rather than directly proving robustness to errors made by an automated segmentation model.

## 8. Prediction Stability and Explanation Stability

The research investigates two related but distinct aspects of model behaviour.

### Prediction Stability

Prediction stability examines whether the classifier produces similar probabilities and classification decisions when the optic-cup geometry changes.

The analysis considers the absolute change in predicted probabilities and whether the predicted class changes.

### Explanation Stability

Explanation stability examines whether the feature contributions identified by SHAP remain similar after the same perturbations.

Mean SHAP attribution cosine similarity is used to quantify the similarity between explanations.

**Reported perturbation findings:**

- Mean SHAP attribution cosine similarity ranged from **0.9690 to 0.9914**.
- Mean absolute changes in predicted probability ranged from **0.0166 to 0.0405**.
- Stronger perturbations generally produced larger changes in predicted probabilities and SHAP attributions.

These findings help characterize how sensitive the model's predictions and explanations are to controlled changes in optic-cup geometry.

## 9. Additional Experimental Analyses

The project also contains additional investigations that provide context for evaluating the classification pipeline.

### Nested Cross-Validation

Nested cross-validation is used as an additional model-evaluation procedure. Its predictions and results are stored separately from baseline cross-validation and held-out evaluation.

### Feature Sensitivity Analysis

Feature-sensitivity experiments examine how changes in geometric measurements affect model behaviour.

### Dataset-Shift Analysis

Feature distributions are compared between the development and held-out partitions of RIM-ONE DL.

The analysis identified differences in certain geometric features, including disc fill ratio and horizontal CDR in the normal-image subset.

These are within-dataset partition comparisons, not external-dataset validation.

### Selective Prediction

An exploratory selective-prediction analysis examines whether predictions can be retained for cases with higher model confidence while referring other cases for review.

This analysis is exploratory and should not be interpreted as a clinically validated referral policy.

## 10. Held-Out Evaluation Results

The final saved Logistic Regression evaluation uses a decision threshold of 0.48.

| Metric | Held-Out Result |
|---|---:|
| Accuracy | 83.91% |
| Precision | 70.00% |
| Sensitivity | 87.50% |
| Specificity | 82.20% |
| Balanced Accuracy | 84.85% |
| F1-score | 77.78% |
| ROC-AUC | 92.75% |

**Confusion Matrix**

| | Predicted Normal | Predicted Glaucoma |
|---|---:|---:|
| Actual Normal | 97 | 21 |
| Actual Glaucoma | 7 | 49 |

The held-out results are reported separately from baseline and nested cross-validation because they represent different evaluation protocols.

## 11. Main Research Contributions

The main contributions of this work are:

1. Development of a glaucoma classification pipeline based on handcrafted geometric features derived from optic-disc and optic-cup structures.
2. Evaluation of Random Forest and Logistic Regression as conventional machine-learning classifiers.
3. Application of explainable AI techniques, particularly SHAP, to investigate the contributions of geometric features.
4. Controlled optic-cup mask erosion and dilation experiments to investigate the sensitivity of extracted features and model predictions.
5. Joint evaluation of prediction stability and SHAP explanation stability under the same perturbation conditions.
6. Additional analysis of feature sensitivity, nested cross-validation, selective prediction, and within-dataset feature-distribution differences.

## 12. Limitations and Future Work

The current experiments have several limitations:

- Evaluation is based on the RIM-ONE DL dataset.
- The held-out test set contains 174 images, including 56 glaucoma cases.
- The perturbation experiments use reference segmentation masks and synthetic geometry changes.
- The results do not establish robustness to real-world automated segmentation errors.
- Within-dataset feature comparisons do not establish generalization to other hospitals or datasets.
- The experiments do not establish clinical readiness or replace professional ophthalmic assessment.

Future work can investigate:

- Independent external validation using additional retinal datasets.
- Evaluation using optic-cup masks predicted by automated segmentation models.
- Further investigation of segmentation errors and their effects on geometric features.
- More extensive explanation-stability experiments.
- Validation using larger and more diverse retinal image collections.

## 13. Repository Structure

```text
Explainable-Glaucoma-Detection/
│
├── docs/
│   └── Project documentation and references
│
├── figures/
│   └── Research figures and visualizations
│
├── models/
│   └── Saved classification model artifacts
│
├── notebooks/
│   ├── 01_complete_research_workbook.ipynb
│   ├── 02_earlier_experiment_snapshot.ipynb
│   └── data/
│
├── results/
│   ├── audits/
│   ├── classification/
│   ├── explainability_stability/
│   └── Other saved experimental results
│
├── src/
│   └── Python source code
│
└── README.md
```

## 14. Reproducibility and Usage

The repository contains research notebooks, Python source code, selected experimental results, figures, documentation, and saved model artifacts.

For the complete experimental workflow:

1. Open the main research notebook in Google Colab or a compatible Jupyter environment.
2. Review the dependency and source-code documentation.
3. Configure the required dataset and file paths.
4. Follow the notebook's documented execution order.
5. Refer to the saved result tables and figures for the reported experiments.

Some notebooks depend on saved intermediate files and Google Drive paths. A fresh end-to-end execution has not been established as part of this public release. Users should review the documentation before attempting reproduction.

Some saved model artifacts were created using specific library versions. Refer to the dependency documentation and validate model behaviour when loading them in a different environment.

## 15. Data and Model Availability

The public repository contains selected research code, notebooks, results, figures, documentation, and smaller model artifacts.

The original RIM-ONE DL images, reference segmentation masks, complete project report, and large U-Net checkpoint are not included in this public repository.

Users should obtain datasets from their official sources and review their applicable usage and redistribution terms.

## 16. Academic Project Information

**Project Title:** Explainable Glaucoma Detection Using Handcrafted Retinal Features and Machine Learning

**Institution:** Amrita Vishwa Vidyapeetham, Bengaluru

**Department:** Computer Science and Engineering

**Project Type:** Team Academic Research Project

**Implementation:** Independently implemented and developed by the repository owner as part of the team academic project.

## 17. References

The research references used throughout the project are documented in:

`docs/REFERENCES.md`

Please refer to that file for the bibliography and source details.

---

**Disclaimer:** This project is an academic research implementation. It is not a clinically validated diagnostic system and should not be used as a substitute for professional medical evaluation.
