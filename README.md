# OULAD Student Withdrawal Prediction

A machine learning project exploring early prediction of student withdrawal in online education using the Open University Learning Analytics Dataset (OULAD).

## Overview

Student withdrawal is a significant challenge in online education. Identifying students at risk of withdrawing early can help educational institutions provide timely academic support and potentially improve student retention.

This project aims to develop classification models that predict student withdrawal using academic, assessment and Virtual Learning Environment (VLE) interaction data.

A key focus is investigating how prediction performance changes when models are trained using information available at different stages of a course.

## Dataset

**Open University Learning Analytics Dataset (OULAD)**

The dataset contains anonymised student-level information across multiple interconnected tables, covering:

- Student demographics and course registrations
- Assessment submissions and results
- Virtual Learning Environment interactions
- Course and presentation information

**Source:** [UCI Machine Learning Repository – OULAD](https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset)

**DOI:** [10.24432/C5KK69](https://doi.org/10.24432/C5KK69)

**Licence:** CC BY 4.0

The raw dataset is not included in this repository. It can be obtained from the source linked above.

## Repository Structure

```text
oulad-student-withdrawal-prediction/
│
├── data/
│   └── raw/                  # Original dataset files
│
├── notebooks/
│   └── dataset_inspection.ipynb
│                              # Initial dataset inspection
│
├── README.md                  # Project documentation
└── .gitignore                 # Files excluded from version control
```

The repository is organised to separate raw data from analysis notebooks and project documentation.

Additional notebooks and source files will be added as the project progresses.

## Project Objectives

- Understand and explore the relational structure of the OULAD dataset.
- Perform data cleaning, preprocessing and exploratory data analysis.
- Integrate information from multiple interconnected datasets.
- Engineer features representing early student engagement and academic performance.
- Develop machine learning models for student withdrawal prediction.
- Compare prediction performance across 2-week, 4-week and 6-week observation windows.
- Evaluate model performance using appropriate classification metrics.
- Investigate data leakage and fairness considerations.

## Methodology

The project follows a structured machine learning workflow:

1. **Dataset Inspection:** Understand individual datasets, their attributes and relationships.
2. **Data Integration:** Establish relationships between tables and construct analysis-ready datasets.
3. **Data Preprocessing:** Handle missing values, inconsistent records and data types.
4. **Exploratory Data Analysis:** Investigate student behaviour, assessment patterns and withdrawal trends.
5. **Feature Engineering:** Construct meaningful features using information available within defined observation windows.
6. **Model Development:** Train and compare classification algorithms.
7. **Model Evaluation:** Assess predictive performance and compare observation windows.
8. **Interpretation:** Examine model behaviour, potential data leakage and fairness.

## Prediction Windows

An important aspect of this project is comparing three early-course observation windows:

| Observation Window | Purpose |
|---|---|
| 2 Weeks | Investigate very early withdrawal prediction |
| 4 Weeks | Evaluate prediction with additional behavioural information |
| 6 Weeks | Assess the impact of a longer observation period |

The goal is to investigate the trade-off between early identification and predictive performance.

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Development | Jupyter Notebook |
| Version Control | Git, GitHub |

## Evaluation

Model evaluation will consider relevant classification metrics, including:

- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Particular attention will be given to recall, since failing to identify students at risk of withdrawal can limit the usefulness of an early-warning system.

## Project Status

**Currently in progress.**

Dataset inspection and initial exploration of the relationships between the interconnected tables are underway. Data preparation and subsequent stages of the machine learning workflow are being developed progressively.

Further updates will be documented as the project evolves.

## Acknowledgements

The project uses the Open University Learning Analytics Dataset (OULAD), developed by researchers at The Open University.

Dataset source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset)