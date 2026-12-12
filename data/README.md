# Data Directory Guide

This directory defines how datasets are organized, accessed, processed, and shared throughout the F1 Intelligence Project.

All team members must follow the same data organization and handling rules to ensure consistency, reproducibility, and data integrity.

---

## 1. Directory Structure

```text
data/
│
├── README.md
│
├── raw/
│   └── Original dataset files (not uploaded to GitHub)
│
└── processed/
    └── Cleaned and approved datasets
```

### raw/

Contains the original Formula 1 dataset files exactly as received.

The original dataset is organized into five groups:

| Folder | Description |
|---|---|
| Training_2010_2022 | Training datasets |
| Validation_2023_2024 | Validation datasets |
| Testing_2025 | Testing datasets |
| Shared_Tables | Shared reference tables |
| Additional_Tables | Additional supporting tables |

**Rules:**

- Raw data must never be modified directly.
- Do not overwrite original CSV files.
- All cleaning and transformations must be performed on working copies.
- The complete raw dataset is stored in each team member's Google Drive.
- The raw dataset must not be uploaded to this GitHub repository.

### processed/

Contains datasets produced during the project workflow.

Examples include:

- Cleaned datasets.
- Validated intermediate datasets.
- Approved datasets prepared for EDA.
- Final feature datasets prepared for modeling.

**Rules:**

- Every output must have a clear and meaningful filename.
- Processed data must be traceable to its original source.
- Document important transformations.
- Do not overwrite important outputs without agreement.
- Do not include temporary or unnecessary files.

---

## 2. Dataset Source & Organization

The original dataset contains 53 CSV files distributed across five folders.

| Dataset Group | Number of CSV Files | Description |
|---|---:|---|
| Training | 10 | Data from 2010 to 2022 |
| Validation | 10 | Data from 2023 to 2024 |
| Testing | 10 | Data from 2025 |
| Shared | 9 | Shared reference tables |
| Additional | 14 | Additional supporting tables |
| **Total** | **53** | **Complete dataset** |

Each team member must download or copy the complete dataset folder to their own Google Drive.

The original folder structure must remain unchanged so the shared loading code works consistently.

---

## 3. Google Drive Setup

### Step 1 — Upload the Dataset

Place the complete dataset folder directly inside your Google Drive.

Example:

```text
MyDrive/
│
└── F1_Intelligence_Complete/
    │
    ├── Training_2010_2022/
    ├── Validation_2023_2024/
    ├── Testing_2025/
    ├── Shared_Tables/
    └── Additional_Tables/
```

The folder name may differ between team members.

### Step 2 — Mount Google Drive in Colab

```python
from google.colab import drive

drive.mount('/content/drive')
```

### Step 3 — Configure the Dataset Path

```python
from pathlib import Path

BASE_PATH = Path(
    "/content/drive/MyDrive/F1_Intelligence_Complete"
)
```

Change only the folder name or path according to your own Google Drive location.

### Step 4 — Run the Shared Loading Notebook

Open:

`notebooks/00_Data_Loading.ipynb`

Run its cells in order.

The notebook verifies the dataset directory, checks the required folders, loads the CSV files, and displays a loading summary.

---

## 4. Loaded Dataset Variables

After successful execution, the following variables should be available:

| Variable | Description |
|---|---|
| `data` | Dictionary containing all five dataset groups |
| `train_raw` | Original training race results |
| `val_raw` | Original validation race results |
| `test_raw` | Original testing race results |
| `shared_tables` | Shared reference tables |
| `additional_tables` | Additional supporting tables |

### Accessing Individual Tables

```python
# Training race results
train_raw.head()

# Training qualifying data
data["training"]["qualifying"].head()

# Shared drivers table
shared_tables["drivers"].head()

# Additional engines table
additional_tables["engines"].head()
```

The loaded tables are kept separate to preserve the original dataset organization.

---

## 5. Data Handling Rules

All team members must follow these rules:

1. Never modify the original raw data.
2. Always create working copies before cleaning or transforming data.
3. Keep training, validation, and testing data separate.
4. Do not use testing data during training or hyperparameter tuning.
5. Do not fit preprocessing transformations using validation or testing data.
6. Document any changes made to datasets.
7. Save approved outputs in the processed directory.
8. Communicate changes that may affect other members' work.
9. Never upload the complete original dataset to GitHub.
10. Do not commit private credentials, API keys, or personal files.

---

## 6. Processing Workflow

The expected data workflow is:

```text
Original Dataset
       |
       v
   raw/
       |
       v
Data Loading & Verification
       |
       v
Working Copies
       |
       v
Data Cleaning
       |
       v
  processed/
       |
       v
Exploratory Data Analysis
       |
       v
Preprocessing & Feature Engineering
       |
       v
Machine Learning
```

Raw data remains unchanged throughout the entire process.

---

## 7. Processed File Naming Convention

Use clear and consistent names for processed outputs.

Suggested naming examples:

```text
race_results_cleaned.csv
qualifying_cleaned.csv
starting_grid_cleaned.csv
modeling_dataset.csv
train_features.csv
validation_features.csv
```

These are naming examples, not a declaration that all these files must be generated.

The final filenames and dataset outputs should be agreed upon by the responsible team members.

---

## 8. GitHub Storage Policy

GitHub is used for sharing:

- Data-loading code.
- Cleaning and preprocessing code.
- Notebooks.
- Documentation.
- Small approved sample outputs when necessary.

Google Drive is used for storing:

- Complete original datasets.
- Large processed datasets.
- Large intermediate files that are not suitable for GitHub.

If a processed file is too large for GitHub, share it through an agreed team storage location and document its name, location, and generation steps in the repository.

---

## 9. Data Integrity & Reproducibility

Every dataset used in analysis or modeling should have a clear origin and processing history.

Team members should be able to answer:

- Which original tables were used?
- What transformations were applied?
- Why were these transformations necessary?
- Which notebook generated the output?
- Is the output training, validation, or testing data?

**Final Rule:** Never replace original data, never mix dataset splits without justification, and always document data transformations.
