# Prompt Engineering Lab

This repository contains the completed work for the Prompt Engineering Lab, including prompt versions, repeated-run experiments, variation testing, and final comparison reports for sentiment analysis, data extraction, and product description tasks.

## Overview

The lab evaluates how prompt design affects output stability, structure, and quality across repeated runs. It compares baseline prompts (v1) with improved prompts (v2 and v3) using exact-match consistency, repeated-run analysis, and average word overlap based on Jaccard similarity.

## How to run

### Requirements

- Python 3.x
- Jupyter Notebook

### Libraries
- `os`
- `json`
- `time`
- `re`
- `textwrap`
- `collections.Counter`
- `pandas`
- `openai`
- `python-dotenv`

### Execution steps

1. Open `prompt_engineering_lab.ipynb` in Jupyter.
2. Run the setup cells to load the API client and helper functions.
3. Run the experiment cells for sentiment, extraction, and product prompts.
4. Run the repeated tests for v1, v2, and v3 prompts as included in the notebook.
5. Run the variation-testing cells for the v3 prompts.
6. Run the final evaluation and comparison cells.
7. Review the generated files in `reports/`, `responses/`, and the project root.

### Re-running final analysis only

If the experiment outputs already exist, you can rerun only the final analysis cells to regenerate:

- exact-match consistency
- average word overlap
- v1 vs v3 comparison tables
- markdown and CSV summary reports

## File structure

### Root files

- `prompt_engineering_lab.ipynb` — main notebook with prompts, experiments, and analysis.
- `lab_summary.md` — summary report for the lab.
- `step13_final_evaluation_report.md` — final markdown report for Step 13.
- `Failure analysis tables.xlsx` / `failure_analysis_table_V1.csv` — tabular analysis outputs.
- `.env` — environment variables, including the API key.
- `.gitignore` — ignored files for version control.

### `reports/`

Baseline consistency reports generated from repeated runs.

- `sentiment_v1_5_report.txt`
- `sentiment_v1_10_report.txt`
- `sentiment_v1_15_report.txt`
- `extraction_v1_5_report.txt`
- `extraction_v1_10_report.txt`
- `extraction_v1_15_report.txt`
- `product_v1_5_report.txt`
- `product_v1_10_report.txt`
- `product_v1_15_report.txt`

### `responses/`

Saved model outputs from repeated runs.

- `sentiment_v1_5_runs.json`
- `sentiment_v1_10_runs.json`
- `sentiment_v1_15_runs.json`
- `sentiment_v2_5_runs.json`
- `sentiment_v3_15_runs.json`
- `extraction_v1_5_runs.json`
- `extraction_v1_10_runs.json`
- `extraction_v1_15_runs.json`
- `extraction_v2_5_runs.json`
- `extraction_v3_15_runs.json`
- `product_v1_5_runs.json`
- `product_v1_10_runs.json`
- `product_v1_15_runs.json`
- `product_v2_5_runs.json`
- `product_v3_15_runs.json`

### `variations/`

Manually Created Variation-testing outputs for v3 prompts.

- `Variations-Sentiment-v3-iterations.txt`
- `Variations-Extraction-v3-CoT.txt`
- `Variations-Product-v3-few-shot-structure.txt`


## Analysis method

Exact-match consistency measures how often repeated responses are identical. Average word overlap uses Jaccard similarity over tokenized word sets to compare response similarity even when wording differs.

## File structure

```text
project-root/
├── prompt_engineering_lab.ipynb
├── README.md
├── .env
├── .gitignore
├── lab_summary.md
├── step13_final_evaluation_report.md
├── failure_analysis_table_V1.csv
├── reports/
│   ├── sentiment_v1_5_report.txt
│   ├── sentiment_v1_10_report.txt
│   ├── sentiment_v1_15_report.txt
│   ├── extraction_v1_5_report.txt
│   ├── extraction_v1_10_report.txt
│   ├── extraction_v1_15_report.txt
│   ├── product_v1_5_report.txt
│   ├── product_v1_10_report.txt
│   └── product_v1_15_report.txt
├── responses/
│   ├── sentiment_v1_5_runs.json
│   ├── sentiment_v1_10_runs.json
│   ├── sentiment_v1_15_runs.json
│   ├── sentiment_v2_5_runs.json
│   ├── sentiment_v3_15_runs.json
│   ├── extraction_v1_5_runs.json
│   ├── extraction_v1_10_runs.json
│   ├── extraction_v1_15_runs.json
│   ├── extraction_v2_5_runs.json
│   ├── extraction_v3_15_runs.json
│   ├── product_v1_5_runs.json
│   ├── product_v1_10_runs.json
│   ├── product_v1_15_runs.json
│   ├── product_v2_5_runs.json
│   └── product_v3_15_runs.json
└── variations/
    ├── Variations-Sentiment-v3-iterations.txt
    ├── Variations-Extraction-v3-CoT.txt
    └── Variations-Product-v3-few-shot-structure.txt
```

### Re-running final analysis only

If the experiment outputs already exist, you can rerun only the final analysis cells to regenerate:

- exact-match consistency
- average word overlap
- v1 vs v3 comparison tables
- markdown and CSV summary reports