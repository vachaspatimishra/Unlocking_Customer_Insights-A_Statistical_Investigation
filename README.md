# 📊 Unlocking Customer Insights: A Statistical Investigation

## 📌 Project Overview

A mid-sized retail company possesses thousands of customer records but lacks clarity on what factors influence customer spending and engagement.

This project applies **Exploratory Data Analysis (EDA)** and **Statistical Hypothesis Testing** to uncover meaningful business insights from customer demographics, spending behavior, engagement metrics, and lifestyle attributes.

The analysis helps answer key business questions such as:

* Do males and females spend differently?
* Does education level affect spending?
* Does marital status influence pet ownership?
* Are older customers less active?
* Does customer spending vary across states?

---

## 🎯 Business Objective

To identify customer behavior patterns and validate business assumptions using statistical techniques, enabling data-driven decision making in marketing, customer retention, and segmentation strategies.

---

## 📂 Dataset Information

| Metric           | Value  |
| ---------------- | ------ |
| Total Records    | 10,675 |
| Unique Customers | 1,000  |
| Features         | 12     |
| Missing Values   | 0      |
| Data Quality     | High   |

### Variables Included

* CustomerID
* Name
* Age
* Gender
* State
* Education
* Married
* MonthlySpend
* DaysSinceLastInteraction
* NumPets
* JoinDate
* TransactionDate

---

# 🔍 Exploratory Data Analysis

## Data Quality Assessment

### Findings

✅ No missing values detected

✅ Date fields converted successfully to datetime format

✅ Dataset contains both demographic and behavioral attributes

---

## Numerical Variables Analysis

### Age

**Observations**

* Mean and median are nearly the same
* Distribution is approximately symmetric
* No significant outliers detected

**Business Insight**

The customer base is well distributed across age groups, making age-based targeting feasible.

---

### Monthly Spend

**Observations**

* Strong right-skewed distribution
* Mean greater than median
* Presence of several high-value spending customers

**Business Insight**

A relatively small customer segment contributes disproportionately to revenue and should be prioritized through loyalty and retention programs.

---

### Days Since Last Interaction

**Observations**

* Right-skewed distribution
* Most customers interacted recently
* Small group of highly inactive customers identified

**Business Insight**

Customer reactivation campaigns should focus on the inactive segment.

---

## Categorical Variables Analysis

### Gender Distribution

**Observation**

Customer distribution is relatively balanced between male and female customers.

**Business Insight**

Broad marketing campaigns can be designed without significant gender bias.

---

### State Distribution

**Top States by Customer Count**

1. California
2. Florida
3. Ohio

**Business Insight**

These states represent major customer hubs and should receive focused marketing investments.

---

## Correlation Analysis

### Findings

Weak correlations observed among numerical variables.

### Business Interpretation

No single customer attribute strongly explains spending behavior.

Customer purchasing decisions appear to be influenced by multiple factors rather than one dominant variable.

---

# 📈 Statistical Hypothesis Testing

All tests were conducted using:

* Confidence Level = 95%
* Significance Level (α) = 0.05

---

## 1️⃣ Gender vs Monthly Spend

### Business Question

Do males and females spend differently?

### Test Used

Independent Two-Sample T-Test

### Results

| Metric  | Value  |
| ------- | ------ |
| p-value | 0.7345 |

### Decision

Fail to reject the null hypothesis.

### Business Insight

No statistically significant spending difference exists between male and female customers.

### Recommendation

Avoid gender-based pricing or promotional strategies.

---

## 2️⃣ Education Level vs Monthly Spend

### Business Question

Does education level impact spending?

### Test Used

One-Way ANOVA

### Results

| Metric  | Value  |
| ------- | ------ |
| p-value | 0.9224 |

### Decision

Fail to reject the null hypothesis.

### Business Insight

Educational qualification does not significantly influence customer spending.

### Recommendation

Segment customers based on behavior rather than education level.

---

## 3️⃣ Marital Status vs Pet Ownership

### Business Question

Is marital status related to pet ownership?

### Test Used

Chi-Square Test of Independence

### Results

| Metric  | Value        |
| ------- | ------------ |
| p-value | 2.40 × 10⁻³⁷ |

### Decision

Reject the null hypothesis.

### Business Insight

A strong relationship exists between marital status and pet ownership.

### Recommendation

Develop pet-focused campaigns tailored to different marital segments.

---

## 4️⃣ Age vs Customer Activity

### Business Question

Are older customers less active?

### Test Used

Pearson Correlation Significance Test

### Results

| Metric  | Value  |
| ------- | ------ |
| p-value | 0.6817 |

### Decision

Fail to reject the null hypothesis.

### Business Insight

Older customers are not less active than younger customers.

### Recommendation

Engagement strategies should focus on customer behavior rather than age demographics.

---

## 5️⃣ State-wise Spend Analysis

### Business Question

Does average spending vary across states?

### Test Used

One-Way ANOVA

### Results

| Metric  | Value  |
| ------- | ------ |
| p-value | 0.3457 |

### Decision

Fail to reject the null hypothesis.

### Business Insight

Average customer spending remains statistically similar across states.

### Recommendation

State-level marketing budgets should focus on customer volume rather than expected spending differences.

---

# 💡 Key Business Insights

## Insight 1

A small group of high-spending customers contributes significantly to revenue.

### Recommendation

Implement VIP and loyalty programs to maximize retention.

---

## Insight 2

Gender has no measurable impact on spending behavior.

### Recommendation

Avoid unnecessary gender-specific pricing strategies.

---

## Insight 3

Education level is not a spending predictor.

### Recommendation

Use behavioral segmentation instead of demographic segmentation.

---

## Insight 4

Marital status strongly influences pet ownership.

### Recommendation

Create personalized pet-product promotions for relevant customer groups.

---

## Insight 5

Customer inactivity is not related to age.

### Recommendation

Build engagement models using interaction history rather than demographics.

---

## Insight 6

Spending patterns remain statistically consistent across states.

### Recommendation

Allocate resources based on customer density rather than state-level spending assumptions.

---

## Insight 7

Most customers spend below $1,000, while a premium segment generates significantly higher spending.

### Recommendation

Develop differentiated retention strategies for premium customers.

---

# 🛠️ Tools Used

* Python
* Pandas
* Matplotlib
* Seaborn
* SciPy
* Statistical Testing

---

# 📚 Statistical Techniques Applied

* Descriptive Statistics
* Distribution Analysis
* Boxplots & Histograms
* Correlation Analysis
* Independent T-Test
* One-Way ANOVA
* Chi-Square Test of Independence
* Pearson Correlation Test

---

# 🏁 Final Conclusion

The analysis reveals that **customer behavior is driven more by spending patterns and engagement behavior than by traditional demographic characteristics**.

### Significant Findings

✅ Marital Status influences Pet Ownership

### Non-Significant Factors

❌ Gender → Spending

❌ Education → Spending

❌ Age → Activity Level

❌ State → Spending

The business should therefore prioritize:

* Behavioral Segmentation
* High-Value Customer Retention
* Customer Engagement Programs
* Personalized Marketing Campaigns

rather than relying heavily on demographic attributes.
