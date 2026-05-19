# Exploratory Data Analysis (EDA) Skill

## Overview

A structured AI agent skill for automated exploratory data analysis. The agent acts as an experienced data analyst — loading tabular data, validating quality, analysing distributions, detecting outliers, and generating a prioritised report with actionable next steps.

## What This Skill Does

Accepts any tabular dataset (CSV, XLSX, JSON, pandas DataFrame) and automatically runs a 7-step EDA pipeline:

| Step | Description |
|---|---|
| 1 — Data Loading | Load file, check structure, report shape and first 5 rows |
| 2 — Validation | Check column types and detect duplicates |
| 3 — Missing Values | Classify each column by missing value risk: LOW / MEDIUM / HIGH |
| 4 — Univariate Analysis | Statistics and cardinality for each numeric and categorical column |
| 5 — Outlier Detection | IQR and Z-score methods with risk classification |
| 6 — Correlations | Pearson correlation, group-by analysis, Chi-square test |
| 7 — Report Generation | Structured report with prioritised findings and next steps |

## Output

```
=== EDA ATSKAITE: [dataset_name] ===

1. DATU PĀRSKATS
   Izmērs: N rindas × M kolonnas
   Skaitliskās kolonnas: [...]
   Grupējamās kolonnas: [...]

2. KVALITĀTES KOPSAVILKUMS
   [HIGH] ...
   [MEDIUM] ...
   [LOW] ...

3. GALVENIE ATKLĀJUMI
   1. ...
   2. ...

4. IETEICAMIE NĀKAMIE SOĻI
   1. ...
   2. ...
```

## Trigger Phrases

The skill activates on requests such as:

- "Izanalizē šo failu"
- "Vai datos ir kļūdas?"
- "Sagatavo datus modelēšanai"
- "Analyze this dataset"
- "Is this data ready for ML?"
- "Give me a data quality report"

## Constraints

- Does **not** modify or delete data without user confirmation
- Does **not** assume a target column without explicit instruction
- Does **not** provide business recommendations with fewer than 30 rows
- Reports uncertainty when column type or business context is unclear

## Pipeline Position

This skill is designed as the **first step** in a data analytics pipeline:

```
[exploratory-data-analysis]  ← this skill
        ↓
[data-cleaning]
        ↓
[feature-engineering]
        ↓
[model-training]
        ↓
[business-report-generation]
```

The skill passes structured JSON to the next agent containing: columns to exclude, recommended fill strategies, identified outliers, and target variable confirmation.
