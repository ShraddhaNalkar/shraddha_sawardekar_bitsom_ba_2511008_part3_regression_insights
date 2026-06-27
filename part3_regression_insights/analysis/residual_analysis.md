# Residual Analysis

## What is a Residual?

A residual is the difference between what actually happened and what the model predicted.

If a store had actual sales of Rs 800,000 and the model predicted Rs 750,000 then the residual is +50,000. The model underestimated that store.

If the residual is negative it means the model overestimated and the store did worse than expected.

Residuals help us understand where the model works well and where it struggles.

---

## How We Calculated Residuals

We used the multiple regression model (Model 3) to generate predicted sales for all 320 records in the dataset.

The formula used was:

predicted_sales = 30213.15 + (28.527 x footfall) + (1.1846 x marketing_spend) + (3047.97 x inventory_availability_pct) + (14214.32 x customer_rating) + (-49245.12 x avg_discount_pct) + (3040.77 x staff_count) + dummy variable adjustments for region and store type

Then:

residual = actual monthly_sales minus predicted_sales

This is shown in the Predictions and Residuals sheet inside regression_workbook.xlsx.

---

## Stores Where the Model Underestimated (Largest Positive Residuals)

These stores performed better than the model expected.

| Store | Region | Store Type | Actual Sales | Predicted Sales | Residual |
|-------|--------|------------|-------------|-----------------|----------|
| STR-1028 | East | Mall | 713,611 | 601,419 | +112,192 |
| STR-1073 | East | Residential | 813,317 | 711,191 | +102,125 |
| STR-1030 | West | Residential | 820,519 | 730,256 | +90,263 |
| STR-1026 | East | Mall | 625,514 | 536,308 | +89,206 |
| STR-1027 | West | High Street | 795,154 | 708,389 | +86,765 |

**What this might mean in business terms:**

These stores are outperforming what the numbers suggest they should. There could be factors we are not measuring. For example strong store managers, loyal local customer bases, special promotions run locally or a particularly good product mix. These stores are worth studying more closely because they might have best practices that other stores could learn from.

---

## Stores Where the Model Overestimated (Largest Negative Residuals)

These stores performed worse than the model expected.

| Store | Region | Store Type | Actual Sales | Predicted Sales | Residual |
|-------|--------|------------|-------------|-----------------|----------|
| STR-1017 | West | High Street | 685,379 | 838,966 | -153,587 |
| STR-1023 | South | Mall | 627,172 | 766,067 | -138,895 |
| STR-1012 | West | Residential | 595,468 | 722,545 | -127,077 |
| STR-1007 | West | Mall | 800,452 | 915,179 | -114,727 |
| STR-1077 | South | Residential | 538,376 | 634,950 | -96,574 |

**What this might mean in business terms:**

These stores had all the right inputs on paper but still underperformed. The model expected them to do better. Possible reasons include poor store layout, staff quality issues, a temporary local issue like road works nearby, a strong competitor opening close by or an unusual month in the data. These stores should be flagged for a closer look.

---

## Patterns in the Residuals

A few things stand out when we look at which stores appear in the lists above.

West region stores appear in both the over-predicted list and the high-performing list. This suggests the West region has more variation than the model can capture with the available variables.

Mall stores appear on both ends too. Some Mall stores outperform expectations and some underperform. Store-level factors like anchor tenant mix or mall foot traffic quality may matter a lot here but we do not have that data.

Residential stores with large positive residuals are interesting because the model gives Residential stores the lowest baseline. If a Residential store is still outperforming predictions it likely has a very strong local customer base.

---

## Is the Model Over-predicting or Under-predicting Certain Store Types?

On balance the model performs reasonably well across store types. However:

Airport stores are harder to predict consistently because their sales are heavily influenced by travel seasons and external events that are not in the dataset.

Mall stores show more spread in residuals than other types. Local mall-level factors may drive performance more than the variables we measured.

Residential stores have smaller residuals on average which means the model does a better job predicting them.

---

## What the Residuals Tell Us About the Model

The fact that most residuals are within plus or minus Rs 50,000 is a good sign. The model is not wildly wrong for most stores.

The largest residuals (above Rs 100,000 in either direction) are mostly outlier situations where something unusual is happening at that specific store. This is expected in any real-world dataset.

The model is a good starting point for understanding what drives sales but store-level investigation is still needed for the stores with very large residuals.
