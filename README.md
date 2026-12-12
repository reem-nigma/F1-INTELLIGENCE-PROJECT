# F1 INTELLIGENCE PROJECT

## 1. Project Overview

F1 Intelligence Project is a collaborative Data Science and Machine Learning project focused on analyzing Formula 1 historical data and investigating the factors associated with drivers' race performance and finishing positions.

The project follows an end-to-end Data Science workflow, starting with problem definition and data understanding, followed by data cleaning, exploratory data analysis, preprocessing, model development, evaluation, explainable AI, and application deployment.

The project uses Formula 1 datasets organized into training, validation, and testing periods, alongside shared reference tables and additional supporting datasets.

> **Important:** The final prediction target, prediction timing, and model input features will be determined after inspecting the available data and completing the initial analysis.

---

## 2. Project Objectives

The main objectives are to:

1. Understand the problem and available Formula 1 datasets.
2. Inspect data structures, quality, and relationships.
3. Clean and validate the data while preserving original source files.
4. Perform Exploratory Data Analysis (EDA) to discover meaningful patterns.
5. Prepare data and engineer relevant features.
6. Develop and compare multiple machine learning algorithms.
7. Evaluate model performance using appropriate metrics and error analysis.
8. Explain model predictions using Explainable AI techniques.
9. Develop an interactive Streamlit application to demonstrate the final solution.

---

## 3. Dataset Overview

The complete dataset contains 53 CSV files organized into five main groups.

| Dataset Folder | Contents |
|---|---|
| Training_2010_2022 | Historical training data (2010–2022) |
| Validation_2023_2024 | Validation data (2023–2024) |
| Testing_2025 | Testing data (2025) |
| Shared_Tables | Shared reference tables |
| Additional_Tables | Additional supporting datasets |

### Dataset Access Policy

Every team member must have access to the complete dataset.

Each member should:

1. Download or copy the complete dataset folder to their own Google Drive.
2. Keep the original folder structure unchanged.
3. Run the shared data-loading notebook.
4. Change only the dataset path (`BASE_PATH`) to match their own Google Drive location.
5. Use the appropriate loaded tables for their assigned tasks.

### Important Data Rules

- Raw data must remain unchanged.
- Never overwrite original CSV files.
- All cleaning and transformations must be performed on copies.
- Processed datasets must be saved separately from raw data.
- Do not upload the complete raw dataset to GitHub.
- Share code, documentation, and approved outputs through the repository.

---

## 4. Team Structure & Responsibilities

The project is divided among four members. Each member is responsible for two consecutive tasks in the project workflow.

### Member 1 — Problem Definition, Data Understanding & Data Cleaning

**Task 1: Problem Definition & Data Understanding**

Responsibilities:

- Define the problem and explain its importance.
- Identify the project objectives and scope.
- Understand the available datasets and their structure.
- Inspect tables, columns, data types, and dimensions.
- Investigate relationships between different tables.
- Identify missing values, duplicates, and initial data quality issues.
- Explore possible target variables and input features without finalizing them prematurely.
- Prepare an initial data inventory and data dictionary.

**Task 2: Data Cleaning**

Responsibilities:

- Investigate missing values and understand their meaning.
- Identify and handle duplicate records when appropriate.
- Correct inconsistent data types.
- Investigate invalid and inconsistent values.
- Investigate outliers where relevant.
- Apply justified cleaning operations.
- Preserve original raw data.
- Validate the cleaned datasets.
- Document all cleaning decisions and modifications.
- Save approved cleaned outputs for the next stage.

**Required Files:**

- `00_Data_Loading.ipynb`
- `01_Problem_Definition_Data_Understanding.ipynb`
- `02_Data_Cleaning.ipynb`
- `src/data_loader.py`
- `documentation/problem_definition.md`
- `documentation/data_dictionary.md`
- `documentation/cleaning_report.md`

**Expected Deliverables:**

- Problem definition.
- Initial data inventory.
- Data quality assessment.
- Data dictionary.
- Cleaned datasets.
- Cleaning report.

**Handoff to Member 2:**

Member 1 must provide the cleaned datasets, data dictionary, and cleaning report. Member 2 must understand the cleaning decisions before starting EDA.

---

### Member 2 — Exploratory Data Analysis & Data Preprocessing

**Task 3: Exploratory Data Analysis (EDA)**

Responsibilities:

- Explore the cleaned datasets.
- Perform univariate analysis.
- Perform bivariate analysis.
- Perform multivariate analysis.
- Investigate distributions, relationships, patterns, and outliers.
- Check data quality issues that may affect analysis.
- Create meaningful and properly labeled visualizations.
- Identify at least three evidence-based findings.
- Interpret every important visualization.
- Explain how findings affect feature selection, feature engineering, and modeling risks.

**Task 4: Data Preprocessing & Feature Engineering**

Responsibilities:

- Define the final modeling dataset based on the agreed problem definition and EDA findings.
- Identify the target variable and input features.
- Separate features (X) and target (y), where applicable.
- Prepare the training and validation datasets.
- Handle missing values using justified methods.
- Encode categorical variables.
- Apply scaling or normalization when required.
- Engineer meaningful features based on analytical findings.
- Prevent data leakage.
- Fit preprocessing transformations on training data only.
- Document all preprocessing decisions and modifications.
- Prepare reusable preprocessing pipelines.

**Required Files:**

- `03_EDA.ipynb`
- `04_Preprocessing_Feature_Engineering.ipynb`
- `documentation/EDA_findings.md`

**Expected Deliverables:**

- Complete EDA notebook.
- At least three supported analytical findings.
- Visualizations and interpretations.
- Final feature set and target definition.
- Prepared training and validation data.
- Reusable preprocessing pipeline.
- Feature engineering documentation.

**Handoff to Member 3:**

Member 2 must provide the final modeling dataset, feature definitions, target definition, and fitted preprocessing workflow or reproducible pipeline instructions.

---

### Member 3 — Model Building & Model Evaluation

**Task 5: Model Building & Training**

Responsibilities:

- Select three different machine learning algorithms suitable for the finalized problem.
- Explain why each algorithm was selected.
- Build baseline models before hyperparameter tuning.
- Use consistent preprocessing pipelines for fair comparison.
- Train models using the prepared training data.
- Apply cross-validation when appropriate.
- Perform hyperparameter tuning.
- Compare model performance.
- Select candidate models for final evaluation.
- Save the selected fitted model and complete preprocessing pipeline.

**Task 6: Model Evaluation**

Responsibilities:

- Evaluate models using appropriate performance metrics.
- Compare candidate model results.
- Perform error analysis.
- Investigate model reliability and limitations.
- Use validation data for model selection.
- Keep the testing dataset untouched during model development and tuning.
- Perform final testing only after the model and pipeline are finalized.
- Document the final evaluation results.

**Required Files:**

- `05_Model_Training.ipynb`
- `06_Model_Evaluation.ipynb`
- Saved model artifacts inside `models/`

**Expected Deliverables:**

- Three model candidates.
- Baseline results.
- Cross-validation and tuning results.
- Model comparison.
- Final selected model.
- Evaluation metrics.
- Error analysis.
- Saved model and preprocessing pipeline.

**Handoff to Member 4:**

Member 3 must provide the final model, preprocessing pipeline, model input schema, evaluation results, and any supporting artifacts needed for explainability and application development.

---

### Member 4 — Explainable AI & Streamlit Application

**Task 7: Explainable AI (XAI)**

Responsibilities:

- Select an appropriate explanation method, such as SHAP or LIME, depending on model compatibility.
- Explain the overall behavior of the selected model.
- Provide global explanations.
- Provide local explanations for individual predictions.
- Investigate important features.
- Interpret explanations using Formula 1 domain knowledge.
- Explain the limitations of the selected explanation method.
- Prepare visualizations and documented findings.

**Task 8: Streamlit Application & Deployment**

Responsibilities:

- Develop the Streamlit application.
- Load the saved fitted model and preprocessing pipeline.
- Build an understandable user interface.
- Validate user inputs.
- Ensure inputs match the model's expected schema.
- Handle invalid inputs and application errors.
- Display predictions and relevant explanations.
- Test the application using different inputs.
- Integrate outputs from the other team members.
- Prepare instructions for running and deploying the application.

**Required Files:**

- `07_Explainable_AI.ipynb`
- `app/streamlit_app.py`
- Any additional application modules inside `app/`

**Expected Deliverables:**

- Global and local model explanations.
- Explainability visualizations.
- Interpretation and limitations.
- Functional Streamlit application.
- Correct model and preprocessing integration.
- Input validation and error handling.
- Application execution instructions.

---

## 5. Project Workflow & Task Dependencies

The project must follow this order to maintain consistency and avoid duplicated work.

| Stage | Task | Owner | Depends On |
|---|---|---|---|
| 1 | Problem Definition & Data Understanding | Member 1 | Dataset access |
| 2 | Data Cleaning | Member 1 | Stage 1 |
| 3 | Exploratory Data Analysis | Member 2 | Stage 2 |
| 4 | Preprocessing & Feature Engineering | Member 2 | Stage 3 |
| 5 | Model Building & Training | Member 3 | Stage 4 |
| 6 | Model Evaluation | Member 3 | Stage 5 |
| 7 | Explainable AI | Member 4 | Selected model |
| 8 | Streamlit Application | Member 4 | Final model and preprocessing pipeline |

### Workflow Rules

- A member must review the previous stage's deliverables before starting dependent work.
- Any change to the target variable or feature set must be communicated to the entire team.
- If EDA reveals data quality issues, they must be communicated to Member 1.
- Feature engineering decisions should be supported by EDA findings.
- The testing dataset must not be used for training, preprocessing fitting, or hyperparameter tuning.
- The final application must use the same preprocessing logic as the selected trained model.
- Each member must document their work and provide the required deliverables before handing work to the next member.

---

## 6. Repository Structure

The repository follows this structure:

```text
F1-INTELLIGENCE-PROJECT/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── README.md
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 00_Data_Loading.ipynb
│   ├── 01_Problem_Definition_Data_Understanding.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_EDA.ipynb
│   ├── 04_Preprocessing_Feature_Engineering.ipynb
│   ├── 05_Model_Training.ipynb
│   ├── 06_Model_Evaluation.ipynb
│   └── 07_Explainable_AI.ipynb
│
├── src/
│   └── data_loader.py
│
├── documentation/
│   ├── problem_definition.md
│   ├── data_dictionary.md
│   ├── cleaning_report.md
│   └── EDA_findings.md
│
├── models/
│
└── app/
    └── streamlit_app.py
```

### File Naming Rules

- Use the exact notebook names listed above.
- Keep notebook numbering in workflow order.
- Use lowercase names with underscores for Python modules and documentation files.
- Do not create multiple versions of the same official notebook.
- Update existing files rather than creating confusing duplicates.
- Keep temporary experiments separate from official deliverables.

---

## 7. What Each Notebook Must Contain

### `00_Data_Loading.ipynb`

Purpose: Provide a shared and reproducible method for loading all project datasets.

Contents:

1. Google Drive mounting.
2. Dataset root path configuration.
3. Folder existence checks.
4. CSV file discovery and loading.
5. Separate storage of training, validation, testing, shared, and additional tables.
6. Loading summary showing file counts and table dimensions.
7. Verification that required tables were loaded successfully.

All team members should use the same loading logic.

### `01_Problem_Definition_Data_Understanding.ipynb`

Purpose: Understand the problem and inspect the available data.

Contents:

1. Problem statement.
2. Project motivation and objectives.
3. Initial inspection of dataset groups.
4. Table dimensions and column names.
5. Data types.
6. Missing-value overview.
7. Duplicate checks.
8. Initial inspection of possible relationships between tables.
9. Preliminary investigation of possible targets and features.
10. Initial conclusions and unresolved questions.

### `02_Data_Cleaning.ipynb`

Purpose: Clean and validate the data.

Contents:

1. Loading original data.
2. Creating working copies.
3. Identifying missing values.
4. Investigating missing-value meaning.
5. Duplicate detection and handling.
6. Data type corrections.
7. Inconsistent-value checks.
8. Outlier investigation where relevant.
9. Cleaning operations with explanations.
10. Before-and-after validation.
11. Saving cleaned outputs separately.

### `03_EDA.ipynb`

Purpose: Discover meaningful patterns in the cleaned data.

Contents:

1. Univariate analysis.
2. Bivariate analysis.
3. Multivariate analysis.
4. Data quality checks.
5. Visualizations with titles and labels.
6. At least three evidence-based findings.
7. Interpretation of important findings.
8. Implications for feature engineering and modeling.

### `04_Preprocessing_Feature_Engineering.ipynb`

Purpose: Prepare data for machine learning.

Contents:

1. Final target and feature selection.
2. X/y definition.
3. Appropriate training and validation preparation.
4. Missing-value treatment.
5. Categorical encoding.
6. Feature scaling where needed.
7. Feature engineering.
8. Leakage prevention.
9. Training-only fitting of transformations.
10. Final prepared data verification.

### `05_Model_Training.ipynb`

Purpose: Build and compare machine learning models.

Contents:

1. Model selection justification.
2. Baseline models.
3. Training pipelines.
4. Cross-validation.
5. Hyperparameter tuning.
6. Model comparison.
7. Selected model.
8. Model and pipeline saving.

### `06_Model_Evaluation.ipynb`

Purpose: Evaluate model performance and reliability.

Contents:

1. Appropriate evaluation metrics.
2. Validation results.
3. Model comparison.
4. Error analysis.
5. Reliability and limitations.
6. Final evaluation on the untouched testing set.

### `07_Explainable_AI.ipynb`

Purpose: Explain how the selected model produces predictions.

Contents:

1. Explanation method selection.
2. Global model explanations.
3. Local prediction explanations.
4. Interpretation of important features.
5. Domain-related discussion.
6. Limitations of the explanation method.

---

## 8. How to Access and Load the Dataset

The project uses Google Colab for notebook execution.

Each member must have the complete dataset folder in their own Google Drive.

### Step 1 — Mount Google Drive

```python
from google.colab import drive
drive.mount('/content/drive')
```

### Step 2 — Set the Dataset Path

Change this path to match the location of your dataset folder:

```python
from pathlib import Path

BASE_PATH = Path(
    "/content/drive/MyDrive/F1_Intelligence_Complete"
)
```

The folder name above is an example. Use the exact folder name in your own Drive.

### Step 3 — Load the Dataset

Use the shared loading notebook:

`notebooks/00_Data_Loading.ipynb`

The reusable loading code should also be maintained in:

`src/data_loader.py`

The loading process must preserve the five dataset groups separately.

After loading, the following variables are expected:

| Variable | Description |
|---|---|
| `data` | Dictionary containing all dataset groups and tables |
| `train_raw` | Training race results |
| `val_raw` | Validation race results |
| `test_raw` | Testing race results |
| `shared_tables` | Shared reference tables |
| `additional_tables` | Additional supporting tables |

Example access:

```python
train_raw.head()

data["training"]["qualifying"].head()

shared_tables["drivers"].head()

additional_tables["engines"].head()
```

### Step 4 — Verify the Loaded Data

Each member should verify:

- All five dataset groups are loaded.
- Expected CSV files are present.
- Tables have the expected columns.
- Training, validation, and testing remain separate.
- No original data has been modified.

**Important:** Do not concatenate the training, validation, and testing race results into one dataset for model development. Their separation must be preserved.

---

## 9. Data Storage & Output Rules

### Raw Data

Location: `data/raw/`

- Original source data only.
- Read-only.
- Never overwrite or clean directly.
- The complete dataset remains in each member's Google Drive instead of being uploaded to GitHub.

### Processed Data

Location: `data/processed/`

- Cleaned and approved datasets.
- Intermediate outputs required by later tasks.
- Final prepared datasets when appropriate.
- Outputs must be documented so other members know how they were produced.

### Models

Location: `models/`

- Saved trained model.
- Saved fitted preprocessing pipeline.
- Required supporting artifacts.

Do not upload large or unnecessary temporary files.

---

## 10. GitHub Collaboration Rules

To keep the repository organized:

1. Pull the latest changes before starting work.
2. Work only on your assigned files unless a change is agreed upon.
3. Do not delete or rename another member's official files.
4. Do not upload raw datasets, passwords, API keys, or personal credentials.
5. Use meaningful commit messages.
6. Push completed work regularly.
7. Review changes before merging them into the main branch.
8. Communicate changes that affect shared data, features, targets, or model inputs.

### Suggested Commit Messages

```text
Add initial data understanding analysis
Complete data cleaning and validation
Add exploratory data analysis
Implement preprocessing pipeline
Add feature engineering workflow
Train baseline machine learning models
Add model evaluation and error analysis
Implement explainable AI analysis
Add Streamlit application
Update project documentation
```

---

## 11. Tools & Technologies

The project may use the following tools and libraries, depending on the final implementation:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SHAP / LIME
- Streamlit
- Google Colab
- Jupyter Notebook
- Git & GitHub

The exact dependencies must be recorded in `requirements.txt`.

---

## 12. Final Project Deliverables

The completed project should include:

- Documented problem definition.
- Data understanding and data dictionary.
- Cleaned and validated data.
- Exploratory analysis and documented findings.
- Reproducible preprocessing and feature engineering.
- Three different model candidates and comparison.
- Model evaluation and error analysis.
- Explainable AI analysis.
- Saved final model and preprocessing pipeline.
- Functional Streamlit application.
- Complete project documentation.
- Instructions for installation and execution.

**Project principle:** Every result must be reproducible, documented, and supported by the available data.
