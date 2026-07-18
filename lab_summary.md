# W2D5_LAB_Prompt_Engineering_Lab
- Week 2 / Day 5
- Student: Andreas Papachristophorou
- Course: AI Consulting & Integration 2026-07
- Date: 2026-07-17

AI used to speed up the procees of comparisons.


# Executive Summary

***I started with simple prompts and then improved them step by step by adding clearer instructions, examples, and stricter output formats. Some early prompts failed because the model changed wording too much, used the wrong labels, or invented new product names and features, but the later versions were much more stable, especially for data extraction and product descriptions. The most helpful techniques were few-shot examples, chain-of-thought structure, and repeated testing across many runs, because they made the outputs more consistent and easier to compare using exact-match consistency and Jaccard word overlap. If I were doing this again, I would make the sentiment labels stricter earlier, separate reasoning from the final answer more clearly, and use fewer but more targeted examples to reduce wording drift and improve reliability.***



# Answers and Reports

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

**============================================**

## Step 3: Run Prompts 5 Times

**Are responses consistent in format?**  
Not fully. The sentiment analysis responses used a similar general structure, but the exact wording changed from run to run. The data extraction responses were closer to a stable format because they repeatedly used the same fields, but even there the labels and punctuation changed slightly. The product description responses were the least consistent in format because the title, section structure, and level of detail changed a lot across runs.

**Are responses consistent in content?**  
Only partly. The sentiment analysis prompt was mostly consistent in meaning because every response pointed to a positive interpretation, but the phrasing still varied. The data extraction prompt was the most consistent in content because the same facts appeared in every run, including the order number, date, delivery speed, and damaged packaging. The product description prompt was the least consistent in content because the model changed the product name, feature emphasis, and overall marketing message each time.

**What types of variations do you see?**  
The main variations were label changes, punctuation changes, wording changes, and differences in level of detail. In the extraction task, variations appeared as small label differences like “Order Item Number” versus “Order Number.” In the sentiment task, variations appeared mostly as different phrasings of the same idea. In the product description task, the model showed the largest drift by inventing different product names and changing the style, length, and feature list across runs.

## Step 4: Run Prompts 10 Times

**Compare results with the 5-run test**  
The 10-run test confirmed the same basic pattern seen in the 5-run test, but the inconsistency became more visible. The sentiment analysis prompt was still mostly correct in meaning, but the exact wording changed even more across runs, showing that it was not stable in format. The data extraction prompt remained accurate in the facts it captured, but the labels and punctuation became more varied. The product description prompt was still the least consistent, and the 10-run test made its instability even clearer because every run produced a different version of the description.

**Identify if more runs reveal additional failure patterns**  
Yes. Running the prompts more times revealed extra failure patterns that were not as obvious in the 5-run test. In sentiment analysis, the model kept changing between phrases such as “Positive Feedback,” “Customer Satisfaction,” and similar variants, which shows weak control over the exact output. In data extraction, the model started changing field names more aggressively, for example using “Order ID,” “Item Number,” and even “Delivery” instead of “Delivery Speed.” In product description, the model continued inventing new product names and changing the feature list, tone, and structure each time.

**You notice that with more runs, consistency may decrease or new failure patterns emerge**  
That is exactly what happened here. The sentiment prompt became less consistent in wording as the number of runs increased, even though the meaning stayed mostly positive. The extraction prompt showed more label drift and formatting differences, which suggests the prompt needs stricter field instructions. The product prompt remained highly variable across all 10 runs, proving that it is not reliable enough for production use in its current form. More runs helped expose that the v1 prompts are not just slightly inconsistent — they need stronger structure, examples, and constraints.

## Step 5: Run Prompts 15 Times and Create Failure Analysis

## Failure Analysis

### Sentiment Analysis v1
This prompt was usually correct in meaning because the sentiment stayed positive across runs, but it was not stable in exact format or label wording. The main failure pattern was output drift rather than incorrect classification.

### Data Extraction v1
This prompt was fairly reliable in extracting the same facts, but it was not reliable in keeping the same schema. The main failure pattern was inconsistent field naming and formatting, which would be a problem if the output needed to be parsed automatically.

### Product Description v1
This prompt was the least reliable overall. Every run produced a different response, and the model kept changing the product name, structure, features, and marketing style. The main failure pattern was uncontrolled creative generation.

## Part 4: Iteration 2 - Adding Structure & Constraints - Step 9 - 11

### Sentiment Analysis – v1 vs v3

With 15 runs, the original sentiment prompt (v1) always recognized the message as positive but produced 10 different phrasings such as “Positive Feedback”, “Customer Satisfaction”, and “positive review”, which made labels and format unstable.[file:180] In contrast, the few-shot structured prompt (v3) produced the exact same output string `Sentiment: POSITIVE` in all 15 runs, eliminating label drift and achieving perfect format and wording consistency.

### Data Extraction – v1 vs v3

For data extraction, v1 consistently found the correct facts (order `#12345`, March 15th, fast delivery, damaged packaging) but used 11 different phrasings and field labels such as “Order item number”, “Item ordered”, “Delivery Speed”, “Delivery Feedback”, and “Issue with Packaging”, showing noticeable schema drift across 15 runs. The Chain-of-Thought prompt (v3) kept the same core facts but guided the model through explicit reasoning steps and produced very similar “Final extracted fields” sections in every run, stabilizing both the field names and the summary wording while clearly surfacing the main issue (damaged packaging despite fast delivery).

### Product Description – v1 vs v3

The original product description prompt (v1) generated 15 completely different long-form marketing descriptions, changing product names, structure, feature emphasis, and overall style in every run, which maximized creative variety but offered almost no structural consistency.The few-shot + structured prompt (v3) still allowed small wording differences but forced a fixed template (Name, One-liner, three Features) and a stable product identity (“Portable Bluetooth Speaker”), so all 15 runs mentioned the same key attributes (10-hour battery life, water-resistant, portable) in a nearly identical format, greatly reducing drift in both content and structure.

## Part 5: Tuning for Different Tasks
## Step 12: Task Variation Report for v3 Prompts

### Sentiment v3
Across the three sentiment variations, the v3 prompt showed perfect surface consistency: each variation produced 3 total responses with 1 unique response, so exact-match consistency was 100% within each test case. Because all three runs per variation were identical, the average word overlap within each variation is effectively 100%. However, the prompt did **not** work well overall because it labeled the negative complaint, neutral/mixed message, and polite-but-negative message as `Sentiment: POSITIVE` in every run. This means the format is very stable, but the examples appear to over-bias the model toward positive classification. The prompt needs tuning for label accuracy, especially on negative and mixed inputs.

### Data Extraction v3 (CoT)
For all three extraction variations, the v3 Chain-of-Thought prompt extracted the main facts correctly and handled missing information reasonably well, but exact-match consistency was lower: each variation had 3 total responses and 3 unique responses. Word overlap appears high rather than perfect, because the reasoning sections changed in wording while the extracted facts stayed largely the same across runs. The prompt worked well on core extraction quality, especially for identifying `None` when values were missing and for capturing delay or damage issues from the email text. The main weakness is that the reasoning format varies too much, which reduces consistency even when the final extracted fields are accurate. A stronger fixed output template for the final field section would likely improve stability further.

### Product Description v3
The v3 product prompt worked well across the keyboard, gaming mouse, and monitor variations because it preserved the required structure in every run: product name, one-liner, and three feature bullets. Exact-match consistency was low at the wording level, since each variation produced 3 unique responses out of 3 runs, but the word overlap is still fairly high because the same product attributes were repeated consistently. The prompt stayed on-topic and adapted well to each product type without drifting back to the earlier speaker example. This shows that the few-shot + structured format improved control over layout and feature selection even when sentence wording varied. Overall, product v3 works well for structured marketing output, but it still allows moderate wording variation across runs.