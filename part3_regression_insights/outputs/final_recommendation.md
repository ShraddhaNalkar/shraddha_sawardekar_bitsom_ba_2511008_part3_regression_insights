# Final Recommendation

**To:** Retail Chain Leadership Team
**From:** Business Analyst
**Subject:** What is driving monthly sales and what should we do about it?

---

## Which Factors Are Most Strongly Associated with Monthly Sales?

Based on the multiple regression model which explains 83.5% of monthly sales variation here are the key findings.

**Footfall is the strongest driver.** The regression shows that each additional store visitor adds approximately Rs 28.53 to monthly sales. Footfall alone explained 73.6% of sales variation in the simple regression model. This is the single most important variable in the dataset.

**Inventory availability matters a lot.** Each 1 percentage point increase in stock availability is associated with Rs 3,048 more in monthly sales. A store that improves inventory availability from 80% to 90% could see approximately Rs 30,000 more in monthly sales all else equal.

**Customer rating has a big impact.** Each 1 point improvement in the customer rating is associated with Rs 14,214 more in monthly sales. This is a large effect and suggests that service quality and customer experience are commercially important.

**Marketing spend helps but it is not the main driver.** Each Rs 1 of marketing spend adds about Rs 1.18 in predicted sales when all other factors are held constant. Marketing matters but it cannot compensate for low footfall or poor stock availability.

**Staff count makes a difference.** Each additional staff member is associated with Rs 3,041 more in monthly sales. More staff likely means better customer service which connects back to higher ratings and repeat visits.

**Store type and region both matter.** Airport stores significantly outperform Residential stores by Rs 42,282 on average followed by Mall stores at Rs 29,872 and High Street stores at Rs 19,057. South and West regions outperform East by approximately Rs 19,000 and Rs 18,000 respectively.

---

## Which Variables Should Leadership Focus On?

**High priority variables (strong evidence and actionable):**

1. Footfall: This is the most powerful lever. Actions that bring more customers into stores should be the top priority. Examples include better location selection for new stores and local marketing campaigns.

2. Inventory availability: Improving stock availability is clearly worth the effort. Stores should aim for above 90% availability at all times. This is an operational fix with measurable financial impact.

3. Customer rating: A rating improvement of even half a point could add over Rs 7,000 in monthly sales per store. Staff training and service quality programs are worth investing in.

4. Store type: When planning new locations Airport and Mall sites have the highest baseline performance advantage. This should factor into expansion strategy.

---

## Which Variables Should Not Be Over-interpreted?

**avg_discount_pct:** The model shows a negative coefficient for discounts but the result is not statistically significant (p = 0.17). We cannot confidently say discounts hurt sales from this data. The relationship is not clear enough to make decisions on.

**region_North:** North region stores are not significantly different from East region stores in this model (p = 0.45). Do not treat North as a special priority based on this analysis.

**The intercept (30,213):** This is a mathematical anchor point for the equation. It does not mean a store with zero of everything earns Rs 30,213. It just makes the formula work.

**competitor_distance_km:** This variable had 6 missing values and after filling with the median it did not make it into the final model as a key predictor. The relationship between competitor distance and sales may be more complex than a simple linear effect and needs more data to analyze properly.

---

## What Business Action Would We Recommend?

Based on the regression findings we recommend the following actions in order of expected impact.

**Action 1: Prioritize footfall-driving activities for low-footfall stores.**
Identify the bottom 25% of stores by monthly footfall. For those stores run targeted local campaigns, improve signage and consider whether the store location is still viable. The data shows footfall has the largest single effect on sales.

**Action 2: Fix inventory issues at stores with availability below 85%.**
Set a minimum inventory availability target of 85% for all stores and 90% for Airport and Mall stores where the sales impact of stockouts is higher. Every percentage point gained is worth approximately Rs 3,000 in monthly sales.

**Action 3: Launch a structured customer rating improvement program.**
Stores with ratings below 3.5 should be prioritized for staff coaching. A structured customer service training program with clear targets could realistically move ratings by 0.3 to 0.5 points at underperforming stores. Based on the regression that translates to Rs 4,300 to Rs 7,100 per store per month.

**Action 4: Review low-performing Airport and Mall stores specifically.**
These store types have the highest baseline expectations. Any Airport or Mall store performing below the Residential store average is significantly underperforming relative to its type. These stores need immediate investigation.

**Action 5: Investigate the high-residual stores.**
Five stores had actual sales more than Rs 85,000 above what the model predicted. These stores are doing something right that is not captured in the data. A qualitative study of these stores could uncover best practices. Similarly the five stores with the largest negative residuals need a site visit to understand what is going wrong.

---

## Risks and Limitations to Keep in Mind

**The model shows association not causation.** Just because footfall and sales are strongly correlated does not mean simply forcing footfall up will always increase sales. If you run an event that brings in lots of non-buying visitors the actual sales impact may be lower than the coefficient suggests.

**The dataset covers a short time period.** We only have four months of data (January to April 2025). Seasonal effects may not be fully captured. A model built on a full year of data would be more reliable.

**Some important variables may be missing.** The model explains 83.5% of sales variation. The remaining 16.5% is unexplained. Factors like store age, local demographic profile, online competition, product assortment quality and parking availability are not in the dataset but could matter.

**Multicollinearity is a risk.** Variables like footfall and staff_count are likely correlated with each other. When two predictors are correlated the individual coefficients can be less reliable even if the overall model is strong. This is why we should look at the model as a whole rather than acting on individual coefficients in isolation.

**The model is not a prediction tool.** This regression was built to understand relationships and guide decisions. It should not be used to set precise sales targets for individual stores without validation on new data.

---

## Why Regression Shows Association But Not Causation

A regression model finds patterns in data. It tells us that stores with higher footfall tend to have higher sales. But it cannot tell us why that is the case or whether changing one variable will actually change another.

For example higher sales might cause leadership to increase marketing spend at that store rather than marketing spend causing higher sales. In the data both would look the same.

To prove causation we would need a controlled experiment where we randomly change one variable (like marketing spend) for some stores and not others and then measure the difference. That is the same logic as the A/B test in Part 2 of this project.

Regression is a powerful tool for identifying which variables are worth investigating but it is the starting point for decision making not the end point.
