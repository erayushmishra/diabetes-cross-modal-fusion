# Attention-Based Multimodal Deep Learning with Cross-Modal Fusion for Diabetes Screening

This repository contains the final-year project implementation, results, and paper for patient-level diabetes-label screening from paired retinal fundus photographs and limited clinical metadata.

## Project summary

The model receives a patient's left and right fundus images together with age and sex. A frozen ImageNet EfficientNetB0 extracts 49 spatial tokens from each eye. The proposed model uses bidirectional cross-modal attention between the 98 retinal tokens and clinical tokens.

The task uses the `D` diabetes label in ODIR-5K. It is a retrospective screening/classification task, **not** a longitudinal prediction of future diabetes incidence.

## Dataset

- **ODIR-5K** public dataset
- 3,034 usable patients with paired left/right images
- 1,018 diabetes-positive and 2,016 diabetes-negative patients
- Inputs: age, sex, left fundus image, and right fundus image
- Patient-wise stratified split: 2,123 training / 455 validation / 456 test patients

Do not upload the raw ODIR-5K data or any patient-linked data to this repository. In Kaggle, attach the ODIR-5K dataset as an input before running the notebook.

## Models compared

1. Clinical-only Logistic Regression
2. Clinical-only Random Forest
3. Clinical-only MLP
4. Image-only pooled EfficientNetB0 features
5. Image-only attention pooling ablation
6. Concatenation fusion baseline
7. Proposed bidirectional cross-modal attention fusion

## Main results

| Model | ROC-AUC | PR-AUC | Accuracy | Recall | F1-score |
|---|---:|---:|---:|---:|---:|
| Image-only attention | 0.732 ± 0.013 | 0.642 ± 0.022 | 0.669 ± 0.025 | 0.631 ± 0.079 | 0.560 ± 0.021 |
| Concatenation fusion | 0.717 ± 0.010 | 0.617 ± 0.013 | **0.639 ± 0.039** | 0.644 ± 0.068 | 0.545 ± 0.004 |
| Proposed cross-modal attention | **0.735 ± 0.012** | **0.653 ± 0.015** | 0.637 ± 0.039 | **0.727 ± 0.066** | **0.573 ± 0.011** |

The proposed model has the best observed ROC-AUC, PR-AUC, recall, and F1-score. Concatenation has a marginally higher accuracy by 0.2 percentage points, reflecting the recall/specificity trade-off at the validation-selected threshold.

## Repository contents

- `diabetes_cross_modal_fusion.ipynb` - complete Kaggle notebook
- `results/` - result tables, figures, bootstrap analysis, and run configuration
- `research_paper.pdf` - revised project paper

## Reproduction

1. Open `diabetes_cross_modal_fusion.ipynb` in Kaggle.
2. Add the ODIR-5K dataset as notebook input.
3. Enable a GPU runtime.
4. Run all notebook cells.
5. Outputs are written to the `results/` folder.

## Important limitations

- ODIR's diabetes label is partly associated with the retinal record, so this is screening rather than future-risk prediction.
- Only age and sex are available as clinical inputs; glucose, HbA1c, BMI, and blood pressure are unavailable.
- The EfficientNetB0 backbone is frozen.
- No external validation cohort is used.

## Citation

If you use the ODIR-5K dataset, cite the dataset paper and Kaggle source specified by its providers. See `research_paper.pdf` for the full references and methodology.
