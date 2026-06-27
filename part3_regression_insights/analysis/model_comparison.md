# Model Comparison

## Overview

We ran three regression models on the store performance dataset. This document compares them so we can pick the best one for business decisions.

---

## Model 1: Simple Regression using footfall

**What it does:** Uses only the number of store visitors to predict monthly sales.

| Item | Value |
|------|-------|
| Dependent variable | monthly_sales |
| Independent variable | footfall |
| R-squared | 0.7363 |
| Coefficient | 35.68 |
| P-value | less than 0.0001 |

**What R-squared means here:** The model explains 73.6% of the variation in monthly sales. That is a strong result for a single variable.

**Is the variable useful?** Yes. Footfall is highly significant and has a large positive effect on sales.

**Limitation:** This model ignores everything else like marketing spend, store type and region. A store with high footfall but poor stock availability or a bad location might still underperform and this model would not capture that.

---

## Model 2: Simple Regression using marketing_spend

**What it does:** Uses only the monthly marketing budget to predict monthly sales.

| Item | Value |
|------|-------|
| Dependent variable | monthly_sales |
| Independent variable | marketing_spend |
| R-squared | 0.1672 |
| Coefficient | 2.13 |
| P-value | less than 0.0001 |

**What R-squared means here:** The model explains only 16.7% of the variation in monthly sales. Marketing spend matters but it is not enough on its own.

**Is the variable useful?** Moderately. Marketing spend is statistically significant but its effect is much weaker than footfall. A Rs 10,000 increase in marketing spend only adds about Rs 21,300 in predicted sales.

**Limitation:** This model oversimplifies things a lot. A store with a big marketing budget but very low footfall or poor ratings will still have low sales and this model would overestimate that.

---

## Model 3: Multiple Regression with all key predictors

**What it does:** Combines footfall, marketing spend, inventory availability, customer rating, staff count and dummy variables for region and store type to predict monthly sales.

| Item | Value |
|------|-------|
| Dependent variable | monthly_sales |
| Independent variables | 12 predictors including dummy variables |
| R-squared | 0.8353 |
| Adjusted R-squared | 0.8288 |

**What R-squared means here:** The model explains 83.5% of the variation in monthly sales. This is a strong improvement over both simple models.

**Significant variables in this model:**

| Variable | P-value | Direction |
|----------|---------|-----------|
| footfall | less than 0.001 | Positive |
| marketing_spend | less than 0.001 | Positive |
| inventory_availability_pct | less than 0.001 | Positive |
| customer_rating | 0.003 | Positive |
| staff_count | 0.015 | Positive |
| region_South | 0.007 | Positive |
| region_West | 0.004 | Positive |
| type_HighStreet | 0.002 | Positive |
| type_Airport | less than 0.001 | Positive |
| type_Mall | less than 0.001 | Positive |

**Not significant in this model:** avg_discount_pct (p=0.17) and region_North (p=0.45). These variables did not add meaningful predictive power once the other variables were included.

**Limitation:** The model assumes a straight-line relationship between each variable and sales. Real-world effects may not always work that way. Also some variables like staff_count and footfall are likely correlated with each other which can affect how we interpret individual coefficients.

---

## Which Model Should We Use?

The multiple regression model is the clear winner. It explains 83.5% of sales variation compared to 73.6% and 16.7% for the two simple models. It also tells us which specific factors matter and by how much.

The simple models are useful for quick estimates or for explaining things to a non-technical audience but they are too limited for real business decisions.

**Selected model for final analysis: Multiple Regression (Model 3)**
