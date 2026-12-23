# Data sources and setup

The notebooks use two datasets from external providers. Original data files are **not redistributed** with this repository. Download them locally, following the provider's access requirements and terms of use.

## 1. NSCLC histology classification

- **Dataset:** AACR Project GENIE BioPharma Collaborative NSCLC, v2.0-public.
- **Official dataset documentation:** [AACR Project GENIE — BPC NSCLC v2.0-public](https://aacrprojectgenie.org/data/bpc-nsclc-v2-0-public/).
- **Study and clinical data access:** [cBioPortal for GENIE — NSCLC study](https://genie.cbioportal.org/study/summary?id=nsclc_public_genie_bpc), study ID `nsclc_public_genie_bpc`. Registration and acceptance of GENIE's terms may be required.
- **Original publication:** Choudhury et al. (2023), *Clinical Cancer Research*, [doi:10.1158/1078-0432.CCR-23-0580](https://doi.org/10.1158/1078-0432.CCR-23-0580).
- **Expected local filename:** `nsclc_public_genie_bpc_clinical_data.tsv`.
- **Original input:** a tab-separated clinical-data export with 2,004 sample rows and 174 columns, representing 1,846 patients. The classification notebook uses 1,445 samples from 1,321 patients after selecting the two target histologies.

**Download instructions:** Open the study above, complete any required access steps, and export its clinical data for all samples as a tab-delimited file. Save the export with the expected filename in this directory. Do not substitute a different cohort or a patient-only table; the notebook expects sample-level rows and the original column names. If the portal or data release has changed, consult the official dataset documentation and check schema, cohort counts, and file fingerprint before attempting reproduction.

## 2. Drug sensitivity regression (GDSC2)

- **Dataset:** Genomics of Drug Sensitivity in Cancer (GDSC2), fitted dose-response data, release 8.5 (27 October 2023).
- **Official data access:** [GDSC drug data downloads](https://www.cancerrxgene.org/downloads/drug_data); see also [Sanger DepMap documentation](https://depmap.sanger.ac.uk/documentation/frequently-asked-questions/).
- **Exact file:** [GDSC2 fitted dose-response XLSX — Sanger archive](https://cog.sanger.ac.uk/cancerrxgene/GDSC_release8.5/GDSC2_fitted_dose_response_27Oct23.xlsx). An alternative Sanger-hosted link is [Cell Model Passports file](https://cmp.cog.sanger.ac.uk/download/GDSC2_fitted_dose_response_27Oct23.xlsx), listed by the [KG-Registry entry](https://kghub.org/kg-registry/resource/cellmodelpassports/cellmodelpassports.gdsc2_dose_response.html). The exact binary links were identified from published references, but downloads were not re-tested during this documentation update.
- **Reference publication:** Iorio et al. (2016), *Cell*, [doi:10.1016/j.cell.2016.06.017](https://doi.org/10.1016/j.cell.2016.06.017).
- **Expected local filename:** `GDSC2_fitted_dose_response_27Oct23.xlsx` (worksheet `Sheet1`).
- **Original input:** 242,036 observations and 16 columns. The notebook reproducibly samples 80,000 observations and predicts `LN_IC50`.

Download the specified GDSC2 file (not the GDSC1 or combination-screen data), and save it in this directory without renaming its worksheet.

## Local folder structure

After obtaining both datasets:

```text
data/
├── README.md
├── .gitignore
├── nsclc_public_genie_bpc_clinical_data.tsv
└── GDSC2_fitted_dose_response_27Oct23.xlsx
```

Both notebooks automatically look for their input files in the repository's `data/` directory. The classification notebook also accepts `CENG463_DATA_DIR` (directory containing the TSV); the regression notebook accepts `GDSC2_DATA_PATH` (full path to the XLSX). Existing notebook-local file locations remain supported.

### Original input fingerprints (SHA-256)

The following hashes were calculated from the exact files used in the original submitted project. An export produced at a later date may have different metadata, column order or dataset contents; matching the file hash establishes byte-for-byte identity with the submitted input.

| Original filename | SHA-256 |
|---|---|
| `nsclc_public_genie_bpc_clinical_data.tsv` | `7e2a804b035d6496999d04ce67889e52e8b86279b755f67e6c0242b3f7c99183` |
| `GDSC2_fitted_dose_response_27Oct23.xlsx` | `0e99120a14a003dcbd3c27c020f1cfd35e38ee091067a2406f66c0d4dbc1c899` |

Keep raw data, patient/sample-level identifiers, and generated row-level exports out of version control. The local `.gitignore` protects files downloaded into this directory. Check the upstream data access, attribution, and reuse policies; this repository does not grant rights to redistribute the original datasets.
