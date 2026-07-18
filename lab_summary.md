# W2D5_LAB_Prompt_Engineering_Lab
- Week 2 / Day 5
- Student: Andreas Papachristophorou
- Course: AI Consulting & Integration 2026-07
- Date: 2026-07-17

AI used to speed up the procees of comparisons.

# Answers and Reports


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