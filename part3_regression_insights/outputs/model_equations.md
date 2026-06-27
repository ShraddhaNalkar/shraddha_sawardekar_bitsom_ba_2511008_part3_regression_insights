# Model Equations

## Simple Regression Model 1: footfall

**Equation:**

monthly_sales = 446,410.58 + 35.68 x footfall

**What this means:**

If a store has zero visitors in a month the model predicts base sales of Rs 446,411. For every additional visitor that comes to the store monthly sales are expected to go up by Rs 35.68.

For example a store with 8,000 visitors would have predicted sales of:
446,410.58 + 35.68 x 8000 = 446,410.58 + 285,440 = Rs 731,851

**Coefficient explanation:** The coefficient 35.68 tells us how much sales change for each unit change in footfall. It is positive which means more visitors leads to more sales as we would expect.

---

## Simple Regression Model 2: marketing_spend

**Equation:**

monthly_sales = 560,777.35 + 2.13 x marketing_spend

**What this means:**

If a store spends nothing on marketing the model predicts base sales of Rs 560,777. For every extra Rs 1 spent on marketing monthly sales are expected to go up by Rs 2.13.

For example if a store increases marketing spend by Rs 20,000 the predicted sales increase would be:
2.13 x 20,000 = Rs 42,600

**Coefficient explanation:** A return of Rs 2.13 per Rs 1 of marketing spend sounds positive but R-squared is only 0.17 which means marketing spend alone explains very little of what drives sales. Many other factors are at play.

---

## Multiple Regression Model (Final Model)

**Full Equation:**

monthly_sales = 30,213.15
+ 28.527 x footfall
+ 1.1846 x marketing_spend
+ 3,047.97 x inventory_availability_pct
+ 14,214.32 x customer_rating
+ (-49,245.12) x avg_discount_pct
+ 3,040.77 x staff_count
+ 5,269.53 x region_North
+ 19,280.26 x region_South
+ 18,016.80 x region_West
+ 19,057.03 x type_HighStreet
+ 42,282.31 x type_Airport
+ 29,872.11 x type_Mall

**Coefficient Explanations:**

| Variable | Coefficient | What it means in plain English |
|----------|------------|-------------------------------|
| footfall | 28.527 | Each extra store visitor adds Rs 28.53 to monthly sales |
| marketing_spend | 1.1846 | Each extra Rs 1 in marketing adds Rs 1.18 to monthly sales |
| inventory_availability_pct | 3,047.97 | Each 1 percentage point rise in stock availability adds Rs 3,048 to monthly sales |
| customer_rating | 14,214.32 | Each 1 point improvement in customer rating adds Rs 14,214 to monthly sales |
| avg_discount_pct | -49,245.12 | Higher discounts are associated with lower sales. Not statistically significant at 5% level |
| staff_count | 3,040.77 | Each extra staff member adds Rs 3,041 to monthly sales |
| region_North | 5,269.53 | North stores earn Rs 5,270 more than East stores on average (not significant) |
| region_South | 19,280.26 | South stores earn Rs 19,280 more than East stores on average |
| region_West | 18,016.80 | West stores earn Rs 18,017 more than East stores on average |
| type_HighStreet | 19,057.03 | High Street stores earn Rs 19,057 more than Residential stores |
| type_Airport | 42,282.31 | Airport stores earn Rs 42,282 more than Residential stores |
| type_Mall | 29,872.11 | Mall stores earn Rs 29,872 more than Residential stores |

---

## How Dummy Variables Work

Categorical variables like region and store_type cannot be put directly into a regression. We need to convert them into numbers. We do this by creating dummy variables.

A dummy variable is a column that is either 0 or 1. It represents whether a store belongs to a particular category or not.

**Region dummies (reference category: East)**

We have 4 regions: East, North, South and West. We created 3 dummy variables and left East out as the reference.

| Dummy | Value = 1 when | Value = 0 when |
|-------|---------------|----------------|
| region_North | Store is in North | Store is in any other region |
| region_South | Store is in South | Store is in any other region |
| region_West | Store is in West | Store is in any other region |

If all three dummies are 0 it means the store is in East. That is the reference category.

Why do we leave one out? If we included all four regions we would create perfect overlap in the data and the regression math would break. The reference category is the one we compare everything else to.

**Store type dummies (reference category: Residential)**

We have 4 store types: Residential, High Street, Airport and Mall. We created 3 dummy variables and left Residential out as the reference.

| Dummy | Value = 1 when | Value = 0 when |
|-------|---------------|----------------|
| type_HighStreet | Store is a High Street store | Store is any other type |
| type_Airport | Store is an Airport store | Store is any other type |
| type_Mall | Store is a Mall store | Store is any other type |

If all three dummies are 0 it means the store is Residential.

---

## Final Model Selected

**Multiple Regression (Model 3)** is the final model.

**Reason for selecting it:**

Model 3 has an R-squared of 0.8353 which means it explains 83.5% of the variation in monthly sales. This is much better than Model 1 at 73.6% and Model 2 at 16.7%. It also includes multiple business-relevant variables so leadership can see which specific factors are driving sales and by how much. The adjusted R-squared of 0.8288 confirms the improvement is real and not just because we added more variables.
