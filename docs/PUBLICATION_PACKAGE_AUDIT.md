# Public Repository Package Audit

## Checked against

- Supplied academic report: `Team 8.pdf` (10 pages).
- Supplied results archive: `glaucoma_research-20261212T085103Z-1-001.zip`.
- Supplied 691-cell Colab notebook: `Untitled21 (15).ipynb`.
- Supplied 202-cell notebook preserved inside the results archive.
- Supplied Python export: `untitled21 (1).py`.

## Corrections made to this package

- Removed a redundant third copy of the 202-cell notebook.
- Retained the 691-cell notebook as the main workbook and the 202-cell notebook
  as an earlier snapshot.
- Added the supplied Python export after removing the original Colab notebook URL
  from its header.
- Added report-linked segmentation threshold, XGBoost, SHAP, conformal, and audit
  tables that were missing from the earlier upload ZIP.
- Rewrote stale reproducibility/source notes that conflicted with the supplied
  report's U-Net, held-out perturbation, and conformal analyses.
- Removed an older claim-evidence matrix whose statements conflicted with the
  report's held-out perturbation protocol.
- Renamed the source archive's checksum manifest so it is not mistaken for a
  checksum of this repository package.
- Removed a zero-byte U-Net training-history placeholder and added the report's
  31-item reference list as a separate documentation file.

## Important limitations and exclusions

- The report PDF is not included because it contains contact details for multiple
  students and faculty. Add it only after reviewing and obtaining permission for
  any personal details it contains.
- Raw RIM-ONE DL images and reference masks are not included; obtain them from
  their official source and follow the dataset terms.
- The large U-Net checkpoint is not included in this first upload package. It
  needs a separate large-file hosting decision and a redistribution check.
- The notebook depends on Google Drive paths and saved intermediate files. A
  clean-runtime, full end-to-end run has not been verified.
- The three serialized model files were successfully deserialized in the audit
  environment. The Logistic Regression objects were created with scikit-learn 1.6.1
  and were opened under scikit-learn 1.8.0, which emitted version-compatibility
  warnings. Successful deserialization does not prove prediction equivalence; use
  the recorded compatible versions and validate predictions before relying on them.

## Final status

This package is a curated public-source upload, not a byte-for-byte copy of every
file in the original research archive. It preserves the main notebook, earlier
snapshot, Python export, report-aligned README, selected result tables, figures,
and small model artefacts. Review dataset and model redistribution permissions
before making the repository public.
