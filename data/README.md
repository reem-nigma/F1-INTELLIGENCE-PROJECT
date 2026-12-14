# Data Directory

This directory contains the project's data organization guidelines and defines how raw and processed datasets should be managed.

## 1. Dataset Overview

The F1 Intelligence Project uses a dataset consisting of 53 CSV files organized into five groups:

| Dataset Group | CSV Files | Description |
|---|---:|---|
| Training_2010_2022 | 10 | Historical training data (2010–2022) |
| Validation_2023_2024 | 10 | Validation data (2023–2024) |
| Testing_2025 | 10 | Testing data (2025) |
| Shared_Tables | 9 | Shared supporting tables |
| Additional_Tables | 14 | Additional supporting tables |
| **Total** | **53** | |

## 2. Dataset Storage

The complete raw dataset is stored separately on Google Drive.

Each team member must have their own accessible copy of the dataset folder.

The original raw CSV files must not be uploaded to GitHub.

## 3. Directory Structure

```text
data/
│
├── README.md
│
├── raw/
│   └── .gitkeep
│
└── processed/
    └── .gitkeep
```

### raw/

Reserved for raw dataset files if local copies are needed in the future.

The original dataset currently remains on Google Drive.

### processed/

Contains the cleaned main race-results datasets produced by Task 2. The current files are:

| File | Dataset | Rows | Columns |
|---|---|---:|---:|
| `train_clean.csv` | Training (2010–2022) | 5,517 | 35 |
| `validation_clean.csv` | Validation (2023–2024) | 919 | 35 |
| `test_clean.csv` | Testing (2025) | 480 | 35 |

These files are the handoff from Task 2 to the subsequent EDA and preprocessing tasks.

## 4. Loading the Dataset

All dataset-loading operations are handled through one shared notebook:

`notebooks/00_Data_Loading.ipynb`

This notebook contains the complete loading code. No separate Python loading module is required.

### Instructions for Each Team Member

1. Copy the complete dataset folder to their own Google Drive.
2. Open `00_Data_Loading.ipynb` in Google Colab.
3. Mount Google Drive.
4. Update `BASE_PATH` to the exact path of their dataset folder.
5. Run the notebook.
6. Verify the loading summary and confirm that all expected CSV files were loaded.

**Important:** Each member should use the same notebook and loading logic. Only the dataset path may differ.

## 5. Expected Data Groups

After running the shared loading notebook, the following variables will be available:

| Variable | Contents |
|---|---|
| `data` | All loaded tables organized by dataset group |
| `train_raw` | Main training `race_results` DataFrame |
| `val_raw` | Main validation `race_results` DataFrame |
| `test_raw` | Main testing `race_results` DataFrame |
| `shared_tables` | Shared supporting tables |
| `additional_tables` | Additional supporting tables |

These variables provide the starting point for the assigned project tasks.

## 6. Data Handling Rules

- Never overwrite or modify the original raw CSV files.
- Keep raw and processed data separate.
- Investigate missing values before deciding how to handle them.
- Do not automatically remove rows containing missing values.
- Preserve meaningful Formula 1 race outcomes, including retirements and non-finish statuses.
- Document all cleaning and preprocessing decisions.
- Maintain consistent column names and data types.
- Avoid uploading large datasets to GitHub.

## 7. Processed Data Naming

Use descriptive filenames that identify the dataset and processing stage. Task 2 currently exports:

```text
train_clean.csv
validation_clean.csv
test_clean.csv
```

Later preprocessing tasks should use separate filenames so the cleaned handoff files remain unchanged.

## 8. Reproducibility

Every team member should be able to reproduce the loading process by:

- Using the same dataset version.
- Running the shared loading notebook.
- Setting the correct Google Drive dataset path.
- Following the documented data-handling rules.

The shared loading notebook should remain the single reference for loading the project's original dataset.
