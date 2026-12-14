# F1 INTELLIGENCE PROJECT

## 1. Project Overview

The **F1 Intelligence Project** focuses on analyzing historical Formula 1 race data to investigate the factors associated with race performance and develop data-driven insights.

The project follows a complete data science workflow, starting with problem definition and data understanding, followed by data cleaning, exploratory data analysis, preprocessing, feature engineering, model development, evaluation, explainable AI, and application development.

The project currently defines two supervised prediction tasks based on the main `race_results` tables: (1) classification of a driver's result as `Classified` or `Not Classified`, using `classificationTarget`; and (2) regression to predict `positionNumber` for records with a valid finishing position. Input features must be available before the race starts to avoid data leakage.

## 2. Project Objectives

- Understand the structure and quality of historical Formula 1 data.
- Predict driver classification status (`Classified` / `Not Classified`) and finishing position using pre-race information.
- Identify patterns and relationships related to race performance.
- Prepare reliable datasets for machine learning.
- Develop and compare suitable machine learning models.
- Explain model behavior and predictions using Explainable AI techniques.
- Build an interactive application to present the project's results.

## 3. Dataset Overview

The project dataset is organized into five main folders containing **53 CSV files**.

| Dataset Group | Description | CSV Files |
|---|---|---:|
| Training_2010_2022 | Historical training data (2010–2022) | 10 |
| Validation_2023_2024 | Validation data (2023–2024) | 10 |
| Testing_2025 | Testing data (2025) | 10 |
| Shared_Tables | Tables shared across dataset splits | 9 |
| Additional_Tables | Additional supporting data | 14 |
| **Total** | | **53** |

### Dataset Usage

- Training data: Used for model training and training-stage analysis.
- Validation data: Used for model selection and validation.
- Testing data: Reserved for final evaluation.
- Shared tables: Provide supporting information that may be required when connecting or enriching the main datasets.
- Additional tables: Provide supplementary information for analysis and feature development.

The raw dataset is stored separately on Google Drive and is not uploaded to this GitHub repository.

## 4. Team Structure and Responsibilities

The project team consists of **four members**. Each member is responsible for two consecutive tasks in the project workflow.

### Member 1 — Problem Definition, Data Understanding & Data Cleaning

**Task 1: Problem Definition and Data Understanding**

Responsibilities:
- Define the project problem and its business or analytical context.
- Understand the available datasets and their structures.
- Inspect columns, data types, row counts, and relationships.
- Identify relevant tables and potential target variables.
- Document initial data-quality observations.

Expected files:
- `01_Problem_Definition_Data_Understanding.ipynb`
- Supporting documentation when needed.

**Task 2: Data Cleaning**

Responsibilities:
- Investigate missing values and their meanings.
- Identify duplicate records.
- Check inconsistent values and data types.
- Handle invalid or inconsistent records when justified.
- Preserve meaningful Formula 1 race outcomes, including retirements and other non-finish statuses.
- Document all cleaning decisions.

Expected files:
- `02_Data_Cleaning.ipynb`
- Cleaned datasets exported to `data/processed/` as `train_clean.csv`, `validation_clean.csv`, and `test_clean.csv`.

**Handoff to Member 2:**

Provide cleaned and documented datasets, together with a clear explanation of the cleaning decisions and any remaining data-quality limitations.

---

### Member 2 — Exploratory Data Analysis & Data Preprocessing

**Task 3: Exploratory Data Analysis (EDA)**

Responsibilities:
- Perform univariate analysis.
- Perform bivariate analysis.
- Investigate multivariate relationships.
- Analyze distributions, correlations, trends, and patterns.
- Identify at least three meaningful findings supported by data.
- Interpret visualizations and explain their relevance to the project.
- Identify potential risks and considerations for feature engineering.

Expected files:
- `03_Exploratory_Data_Analysis.ipynb`
- Figures and supporting outputs when needed.

**Task 4: Data Preprocessing and Feature Engineering**

Responsibilities:
- Define the modeling dataset and prediction target after the problem definition is finalized.
- Separate features and target appropriately.
- Handle missing values using justified methods.
- Encode categorical variables when necessary.
- Apply scaling or transformations when appropriate.
- Engineer relevant features based on domain knowledge and EDA findings.
- Prevent data leakage.
- Fit preprocessing transformations using training data only.
- Respect the temporal nature of Formula 1 data when selecting validation strategies.
- Document all preprocessing decisions.

Expected files:
- `04_Data_Preprocessing_Feature_Engineering.ipynb`
- Processed datasets or preprocessing outputs when required.

**Handoff to Member 3:**

Provide the finalized modeling features, target definition, preprocessing approach, and prepared training and validation data.

---

### Member 3 — Model Building & Model Evaluation

**Task 5: Model Building and Training**

Responsibilities:
- Select three suitable machine learning algorithms.
- Explain why each algorithm is appropriate for the finalized prediction problem.
- Establish baseline models before hyperparameter tuning.
- Build consistent and fair training pipelines.
- Use suitable cross-validation where appropriate.
- Perform hyperparameter tuning.
- Compare model performance during development.

Expected files:
- `05_Model_Building_Training.ipynb`
- Saved model and preprocessing pipeline files when finalized.

**Task 6: Model Evaluation**

Responsibilities:
- Select evaluation metrics appropriate to the prediction task.
- Evaluate and compare the developed models.
- Perform error analysis.
- Investigate model reliability and limitations.
- Use the validation data during model selection.
- Reserve the testing dataset for final evaluation.
- Evaluate the selected model on the untouched testing data at the end.

Expected files:
- `06_Model_Evaluation.ipynb`
- Evaluation results and comparison figures.
- Final selected model and pipeline.

**Handoff to Member 4:**

Provide the selected trained model, complete preprocessing pipeline, evaluation results, and information required to explain and deploy the model.

---

### Member 4 — Explainable AI & Streamlit Application

**Task 7: Explainable AI (XAI)**

Responsibilities:
- Apply suitable explainability techniques, such as SHAP or LIME, depending on model compatibility.
- Explain global model behavior.
- Explain individual predictions.
- Identify the most influential features.
- Interpret the results using Formula 1 domain knowledge.
- Discuss explainability limitations.

Expected files:
- `07_Explainable_AI.ipynb`
- Explainability visualizations and supporting outputs.

**Task 8: Streamlit Application and Deployment**

Responsibilities:
- Develop an interactive Streamlit application.
- Integrate the complete fitted preprocessing and prediction pipeline.
- Validate user inputs.
- Ensure input features match the model's expected schema.
- Display predictions and relevant explanations.
- Handle invalid inputs and errors clearly.
- Provide instructions for running the application locally or deploying it.

Expected files:
- Streamlit application files inside `app/`.
- `app/README.md` or application instructions when needed.

**Final Deliverables:**
- Working Streamlit application.
- Integrated model and preprocessing pipeline.
- Prediction and explainability outputs.
- Application usage instructions.

---

## 5. Project Workflow

The project follows this sequence:

1. Problem Definition and Data Understanding
2. Data Cleaning
3. Exploratory Data Analysis
4. Data Preprocessing and Feature Engineering
5. Model Building and Training
6. Model Evaluation
7. Explainable AI
8. Streamlit Application and Deployment

Each task depends on the outputs of the preceding tasks. Members should communicate before changing shared datasets, feature definitions, or modeling assumptions.

## 6. Repository Structure

```text
F1-INTELLIGENCE-PROJECT/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── README.md
│   ├── raw/
│   │   └── .gitkeep
│   └── processed/
│       └── .gitkeep
│
├── notebooks/
│   ├── 00_Data_Loading.ipynb
│   ├── 01_Problem_Definition_Data_Understanding.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_Exploratory_Data_Analysis.ipynb
│   ├── 04_Data_Preprocessing_Feature_Engineering.ipynb
│   ├── 05_Model_Building_Training.ipynb
│   ├── 06_Model_Evaluation.ipynb
│   └── 07_Explainable_AI.ipynb
│
├── src/
│
├── documentation/
│
├── models/
│
└── app/
```

### Folder Responsibilities

| Folder | Purpose |
|---|---|
| `data/` | Data organization instructions and locations for raw and processed data |
| `notebooks/` | Shared data-loading notebook and task-specific Jupyter notebooks |
| `src/` | Reusable project source code, if needed later |
| `documentation/` | Project documentation, diagrams, and reports |
| `models/` | Final trained models and related artifacts |
| `app/` | Streamlit application files |

## 7. Shared Data Loading

The project uses one shared notebook for loading the dataset:

`notebooks/00_Data_Loading.ipynb`

This notebook contains the complete data-loading code. It is responsible for:

- Mounting Google Drive in Google Colab.
- Defining the dataset directory path.
- Loading CSV files from all five dataset folders.
- Organizing the loaded DataFrames into their corresponding groups.
- Displaying a summary of loaded files and rows.

### Instructions for Team Members

1. Obtain their own copy of the complete dataset folder on Google Drive.
2. Open `00_Data_Loading.ipynb` in Google Colab.
3. Set `BASE_PATH` to the exact location of their dataset folder.
4. Run the notebook cells.
5. Verify that all required files have been loaded successfully.

Each member should use the same loading code and change only the dataset path when necessary.

### Expected Data Variables

The notebook will provide the following variables for subsequent analysis:

- `data`: Dictionary containing all loaded tables, organized by dataset group.
- `train_raw`: Training tables.
- `val_raw`: Validation tables.
- `test_raw`: Testing tables.
- `shared_tables`: Shared tables.
- `additional_tables`: Additional tables.

The original raw data must remain unchanged. Cleaning and preprocessing should be performed separately.

## 8. Data Management Rules

- Never modify the original raw CSV files.
- Do not upload the complete raw dataset to GitHub.
- Keep processed data separate from raw data.
- Document all data-cleaning and transformation decisions.
- Use consistent table and column naming.
- Avoid committing temporary files, large datasets, or unnecessary notebook outputs.
- Ensure that all team members use the same dataset version.

## 9. Collaboration Guidelines

- Each member is responsible for their assigned tasks.
- Follow the agreed task sequence and handoff requirements.
- Do not overwrite another member's work without coordination.
- Use descriptive commit messages.
- Commit completed and tested work.
- Keep shared notebooks and documentation updated.
- Review changes before integrating them into the main branch.

### Suggested Commit Messages

| Change | Commit Message |
|---|---|
| Initial repository setup | `Initialize project repository structure` |
| Dataset instructions | `Add dataset organization guidelines` |
| Data loading notebook | `Add shared data loading notebook` |
| Problem definition | `Add problem definition and data understanding` |
| Data cleaning | `Add data cleaning workflow` |
| EDA | `Add exploratory data analysis` |
| Preprocessing | `Add data preprocessing and feature engineering` |
| Model training | `Add machine learning model training` |
| Evaluation | `Add model evaluation and comparison` |
| Explainability | `Add explainable AI analysis` |
| Application | `Add Streamlit application` |

## 10. Technologies

The project is expected to use the following tools and libraries, depending on the final implementation:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SHAP
- LIME
- Joblib
- Streamlit
- Google Colab
- Git and GitHub

Additional libraries may be introduced if justified by the selected models and project requirements.

## 11. Final Project Deliverables

The final repository should contain:

- Organized project documentation.
- Shared data-loading notebook.
- Task-specific notebooks for all project stages.
- Cleaned and processed data where appropriate.
- Three trained and compared machine learning algorithms.
- Final model evaluation results.
- Explainable AI analysis.
- Saved final model and complete preprocessing pipeline.
- Functional Streamlit application.
- Instructions for reproducing and running the project.

The two prediction targets are defined in Task 1: `classificationTarget` for classification and `positionNumber` for regression. The modeling team must finalize the usable pre-race feature set and ensure that no post-race information or target leakage is introduced.
