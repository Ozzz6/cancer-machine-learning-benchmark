# Cancer Machine Learning Benchmark

**Özlem Molu | CENG 463 — Introduction to Machine Learning | İzmir Institute of Technology (2026)**

Two independent, reproducible machine-learning case studies on oncology data: **histological subtype classification in non-small cell lung cancer (NSCLC)** and **in vitro drug sensitivity prediction in cancer cell lines**. The emphasis is on group-aware evaluation, leakage controls, model comparison, robustness, and interpretable selection—not clinical deployment.

## 1. NSCLC histology classification

**Research question:** Can routinely available clinical characteristics and aggregate genomic features distinguish lung adenocarcinoma from squamous cell carcinoma?

- Dataset: AACR Project GENIE BPC NSCLC (2,004 sample records; 1,846 patients in the source dataset). The binary task retains 1,445 samples from 1,321 patients; 12.3% are squamous.
- Features: age at sequencing, sex, stage at diagnosis, smoking status, mutation count, nonsynonymous TMB, and fraction genome altered.
- Models: dummy baseline, logistic regression, Gaussian and Bernoulli naive Bayes, k-nearest neighbors, decision tree, random forest, AdaBoost, gradient boosting.
- Evaluation: patient-disjoint train/validation/test partitions; stratified group cross-validation and fold-local preprocessing; average precision for tuning and out-of-fold macro-F1 for threshold selection.
- Experiments: controlled leakage demonstrations (invalid settings explicitly marked), class imbalance interventions, feature ablation, perturbation robustness, paired patient bootstrap, and multi-criteria model selection.

### Recorded results (validation)

| Finding | Model | Value |
|---|---|---:|
| Highest macro-F1 | Random Forest | 0.5621 |
| Highest ROC-AUC | Bernoulli Naive Bayes | 0.7182 |
| Highest average precision | k-NN | 0.2146 |
| Highest mean macro-F1 under corruption | Logistic Regression | 0.5589 |
| Final multi-criteria selection | Logistic Regression | 0.9465 (weighted score) |

The dummy classifier achieved 87.89% accuracy while correctly identifying no squamous samples. Group-aware evaluation and class-sensitive metrics are important. Logistic regression was selected for its overall trade-off, not because it was statistically proven superior: bootstrap confidence intervals against k-NN and AdaBoost included zero. In a clinical/genomic ablation, clinical-only features achieved AP 0.2449, genomic-only 0.1433, and combined 0.2376 under the recorded protocol.

![Clinical and genomic feature ablation](results/figures/nsclc_feature_ablation.png)

[ROC and PR curves](results/figures/nsclc_roc_pr_curves.png) · [Robustness](results/figures/nsclc_robustness.png) · [Selection sensitivity](results/figures/nsclc_selection_sensitivity.png)

## 2. Cancer cell-line drug sensitivity regression

**Research question:** How well can drug sensitivity (LN_IC50) be predicted for cancer cell lines held out from training, and does added model complexity improve generalization?

- Dataset: GDSC2 fitted dose-response data (242,036 observations; a reproducible subset of 80,000 used for modeling).
- Inputs: cancer type, drug name, putative molecular target, pathway, minimum and maximum experimental drug concentrations. Cell-line identity is used only for grouping, not as a predictor.
- Models: mean baseline, ordinary least squares (OLS), Ridge, Lasso, Random Forest.
- Evaluation: cell-line-disjoint partitions (51,255 training, 12,712 validation, 16,033 test observations); GroupKFold tuning of regularization strength; fold-local scaling and one-hot encoding.

### Recorded validation results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest | 1.009 | 1.353 | 0.761 |
| OLS | 1.014 | 1.358 | 0.759 |
| Tuned Ridge | 1.014 | 1.358 | 0.759 |
| Tuned Lasso | 1.020 | 1.363 | 0.757 |
| Dummy (mean) | 2.103 | 2.768 | -0.0001 |

Random Forest had the lowest validation RMSE, but its improvement over linear baselines was small. The repeated test evaluation gave RMSE 1.374 and R² 0.752 for Random Forest; **this was not an independent test** because an earlier notebook version had already accessed the same partition.

![Model complexity and generalization](results/figures/gdsc_model_complexity.png)

[Regularization cross-validation](results/figures/gdsc_regularization.png) · [Permutation importance](results/figures/gdsc_feature_importance.png) · [Validation table](results/gdsc_final_validation_candidates.csv) · [Repeated test table](results/gdsc_test_results_repeat.csv)

## Datasets and data access

| Analysis | Dataset and release | Source | Required local input |
|---|---|---|---|
| NSCLC classification | AACR Project GENIE BPC NSCLC v2.0-public | [Official dataset](https://aacrprojectgenie.org/data/bpc-nsclc-v2-0-public/) · [cBioPortal study](https://genie.cbioportal.org/study/summary?id=nsclc_public_genie_bpc) | `data/nsclc_public_genie_bpc_clinical_data.tsv` |
| Drug sensitivity regression | GDSC2 fitted dose-response, release 8.5 (27 Oct 2023) | [Official downloads](https://www.cancerrxgene.org/downloads/drug_data) · [Sanger archive XLSX](https://cog.sanger.ac.uk/cancerrxgene/GDSC_release8.5/GDSC2_fitted_dose_response_27Oct23.xlsx) | `data/GDSC2_fitted_dose_response_27Oct23.xlsx` |

See [data/README.md](data/README.md) for step-by-step data access instructions, original file fingerprints, references, alternate download links, and reuse considerations. Raw datasets are not included.

## Repository structure

```text
data/
  README.md
  .gitignore
classification/
  nsclc_histology_classification.ipynb
  requirements.txt
regression/
  drug_sensitivity_regression.ipynb
  requirements.txt
results/
  figures/
  gdsc_partition_summary.csv
  gdsc_final_validation_candidates.csv
  gdsc_test_results_repeat.csv
```

## Reproduce the experiments

The original experiments used Python 3.13.11 on Windows 10. CPU execution is supported. The requirements files preserve the original reported package versions. Open each notebook in Jupyter or VS Code and run it from its own directory using the corresponding Python environment.

1. Follow the [data access guide](data/README.md) to download the original input files into the root `data/` directory. The notebooks discover those files automatically. For alternative paths, set `CENG463_DATA_DIR` to the directory containing the NSCLC TSV or `GDSC2_DATA_PATH` to the full path of the GDSC2 XLSX. Follow the respective providers' data-use and attribution requirements.
2. Install dependencies in the corresponding directory:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Restart the kernel and run all cells in order. The classification notebook supports `FAST_MODE=1` for reduced-cost checks; use its default (`FAST_MODE=0`) to reproduce the full experiments. Seed 42 is used for the main analyses.
4. Repeat test evaluation is **disabled by default** in both notebooks. Setting the environment variable `RUN_TEST=1` explicitly re-evaluates the previously accessed test partition. Do not report that evaluation as independent.
5. Notebook outputs were cleared for privacy and to remove bulky artifacts; selected aggregate figures and recorded summary tables are retained. When running locally, do not commit notebook outputs containing patient/sample identifiers or generated row-level tables. The classification notebook includes audit/error-analysis cells that display such records locally.

## Limitations

- NSCLC class imbalance, limited aggregate genomic features and a single cohort constrain discrimination and generalizability. Patient-disjoint splits do not establish external-site generalization.
- GDSC2 results address unseen cell lines, not necessarily unseen drugs, tissues, or experimental platforms. Concentration variables are highly collinear, and available inputs lack cell line-specific molecular profiles.
- The test partitions had been accessed previously. Reported results are historical experiment outputs; the repository packaging pass does not constitute a new independent benchmark.
- This is an educational research project, not a validated diagnostic or treatment decision system.

## References

- Choudhury et al. (2023). The GENIE BPC NSCLC cohort. *Clinical Cancer Research*. [DOI](https://doi.org/10.1158/1078-0432.CCR-23-0580).
- Campbell et al. (2016). Distinct patterns of somatic genome alterations in lung adenocarcinomas and squamous cell carcinomas. *Nature Genetics*. [DOI](https://doi.org/10.1038/ng.3564).
- Iorio et al. (2016). A landscape of pharmacogenomic interactions in cancer. *Cell*. [DOI](https://doi.org/10.1016/j.cell.2016.06.017).
- Carli et al. (2025). Learning and actioning general principles of cancer cell drug sensitivity. *Nature Communications*. [DOI](https://doi.org/10.1038/s41467-025-56827-5).

## AI assistance disclosure

ChatGPT Plus (OpenAI) and OpenCode (Big Pickle) supported code development, debugging, experimental workflow organization, and report drafting and editing. Numerical results were derived from the original experiments using real datasets, not generated by an LLM. This portfolio edition was additionally cleaned and documented with AI assistance.
