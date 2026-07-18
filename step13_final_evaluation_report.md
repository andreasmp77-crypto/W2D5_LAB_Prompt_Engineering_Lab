# Step 13: Final Evaluation and Comparison Report

## Comparison Metrics

| Prompt              |   v1 Exact-Match Consistency % |   v1 Avg. Word Overlap % |   v3 Exact-Match Consistency % |   v3 Avg. Word Overlap % |   Delta Exact-Match % |   Delta Word Overlap % |
|:--------------------|-------------------------------:|-------------------------:|-------------------------------:|-------------------------:|----------------------:|-----------------------:|
| Sentiment Analysis  |                           46.7 |                     94.2 |                           93.3 |                    100   |                  46.6 |                    5.8 |
| Data Extraction     |                           13.3 |                     90.9 |                            0   |                     61.4 |                 -13.3 |                  -29.5 |
| Product Description |                            0   |                     48.3 |                            0   |                     74.4 |                   0   |                   26.1 |

## Sentiment Analysis

- v1: High wording variation and loose labels; output format was unstable.
- v3: Very stable format and repetition across runs, but label accuracy still needs improvement.
- Improvement: Strong improvement in consistency and formatting control, limited improvement in correctness.
- Metrics: Exact-match changed from 46.7% to 93.3%, and Avg. Word Overlap changed from 94.2% to 100.0%.

## Data Extraction

- v1: Facts were mostly correct, but field names and schema wording drifted across runs.
- v3: Extracted fields are more controlled, though reasoning text causes exact-match variation.
- Improvement: Better extraction structure and cleaner field control than v1.
- Metrics: Exact-match changed from 13.3% to 0.0%, and Avg. Word Overlap changed from 90.9% to 61.4%.

## Product Description

- v1: Highly creative outputs with major drift in names, structure, and feature wording.
- v3: Much better structure and topic control, though wording still varies between runs.
- Improvement: Largest improvement in prompt discipline, structure, and relevance.
- Metrics: Exact-match changed from 0.0% to 0.0%, and Avg. Word Overlap changed from 48.3% to 74.4%.
