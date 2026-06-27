# shraddha_sawardekar_bitsom_ba_2511008_part3_regression_insights

# Part 3: Regression-Based Business Insights and Model Interpretation

## Business Problem Summary

A retail chain wants to understand what is driving monthly sales across its stores. Leadership is considering actions like increasing marketing spend, improving stock levels, changing discounting strategy and reallocating staff. We used regression analysis to identify which factors matter most and how much each one affects sales.

---

## Dataset Description

The file business_regression_data.xlsx contains 320 rows and 14 columns. Each row represents one store for one month (January to April 2025).

| Column | Type | Description |
|--------|------|-------------|
| store_id | Text | Unique store identifier |
| month | Date | Month of the record |
| region | Category | East, North, South or West |
| store_type | Category | Residential, High Street, Airport or Mall |
| marketing_spend | Number | Monthly marketing budget in Rs |
| footfall | Number | Number of store visitors that month |
| avg_discount_pct | Number | Average discount given as a proportion |
| staff_count | Number | Number of staff working that month |
| inventory_availability_pct | Number | Percentage of stock that was available |
| competitor_distance_km | Number | Distance to nearest competitor in km (6 missing values) |
| holiday_flag | Binary | 1 if month had a public holiday otherwise 0 |
| customer_rating | Number | Average customer rating out of 5 (8 missing values) |
| monthly_sales | Number | Total sales for that month in Rs (dependent variable) |
| monthly_profit | Number | Total profit for that month in Rs |

**Missing values:** competitor_distance_km had 6 missing values and customer_rating had 8. Both were filled with the column median before analysis.

**Variables not used in regression:** store_id is an identifier. month and monthly_profit were excluded because month is just a label and profit is a result of sales not an independent driver.

---

## Dependent and Independent Variables

**Dependent variable (what we are predicting):** monthly_sales

**Independent variables (predictors):**
- Numerical: footfall, marketing_spend, inventory_availability_pct, customer_rating, avg_discount_pct, staff_count, holiday_flag
- Categorical (converted to dummies): region and store_type

**Variables not used:** store_id (identifier only) and monthly_profit (outcome variable like sales)

---

## Regression Approach

We ran three models.

**Model 1 (Simple Regression):** Used footfall alone to predict monthly sales. This gave us a baseline for how much the number of visitors explains.

**Model 2 (Simple Regression):** Used marketing_spend alone to predict monthly sales. This helped us understand marketing contribution in isolation.

**Model 3 (Multiple Regression):** Used all key numerical variables plus dummy variables for region and store type together. This is our final and best model.

---

## Dummy Variable Approach

Categorical variables cannot go directly into regression equations. We converted them into 0/1 dummy variables.

**Region dummies (reference category: East)**
- region_North: 1 if store is in North otherwise 0
- region_South: 1 if store is in South otherwise 0
- region_West: 1 if store is in West otherwise 0

If all three are 0 the store is in East.

**Store type dummies (reference category: Residential)**
- type_HighStreet: 1 if store is High Street otherwise 0
- type_Airport: 1 if store is Airport otherwise 0
- type_Mall: 1 if store is Mall otherwise 0

If all three are 0 the store is Residential.

We always leave one category out (the reference) to avoid a mathematical problem called perfect multicollinearity. The reference category is East for region and Residential for store type.

---

## Model Comparison Summary

| Model | Variables | R-squared | Key Finding |
|-------|-----------|-----------|-------------|
| Simple 1: footfall | footfall only | 0.7363 | Footfall alone explains 73.6% of sales variation |
| Simple 2: marketing | marketing_spend only | 0.1672 | Marketing alone explains only 16.7% |
| Multiple Regression | 12 predictors | 0.8353 | Best model. Explains 83.5% of variation |

---

## Final Model Selected

**Multiple Regression (Model 3)**

R-squared = 0.8353 and Adjusted R-squared = 0.8288

Significant predictors: footfall, marketing_spend, inventory_availability_pct, customer_rating, staff_count, region_South, region_West, type_HighStreet, type_Airport and type_Mall.

Not significant: avg_discount_pct and region_North.

---

## Business Recommendation Summary

1. Footfall is the most powerful driver of sales. Focus on bringing more customers into stores especially in low-footfall locations.

2. Inventory availability has a clear positive effect. Getting stores above 90% stock availability is worth the operational effort.

3. Customer rating improvements translate directly to higher sales. Staff training programs targeting low-rated stores are commercially justified.

4. Airport and Mall stores naturally outperform Residential stores. This should guide expansion location decisions.

5. Marketing spend helps but cannot substitute for low footfall or poor service quality.

---

## Assumptions and Limitations

- The model assumes a straight-line relationship between each predictor and monthly sales. This may not hold perfectly in all cases.
- Multicollinearity exists between variables like footfall and staff_count which can affect how reliable individual coefficients are.
- The dataset covers only four months so seasonal patterns are not fully captured.
- Regression shows correlation not causation. Experiments would be needed to confirm that changing a variable actually changes sales.
- Some important factors are missing from the dataset such as store age, parking, local demographics and product range quality.

---

## Screenshots Included

| File | What It Shows |
|------|--------------|
| screenshots/simple_regression_output.png | Simple regression output for footfall model |
| screenshots/multiple_regression_output.png | Multiple regression output with all predictors |
| screenshots/residuals_preview.png | Predicted sales and residuals table |
| screenshots/model_comparison_preview.png | Side by side comparison of all three models |


