# Telecom Customer Churn – Top 5 Insights

**Dataset:** 7,043 customers and 21 original columns.

1. **Overall churn rate:** 1,869 customers churned (26.5%).
   **What this means:** This is the baseline churn level in the dataset.

2. **Contract type is strongly associated with churn:** Month-to-month customers have the highest churn rate (42.7%), compared with one-year (11.3%) and two-year (2.8%) contracts.
   **What this means:** Customers without a long-term commitment are more likely to leave. This is an association, not proof of causation.

3. **Tenure differs by churn status:** Average tenure is 37.6 months for retained customers and 18.0 months for churned customers.
   **What this means:** Shorter-tenure customers are a key segment to examine for early retention efforts.

4. **Monthly charges are higher on average among churned customers:** $74.44 for churned customers versus $61.27 for retained customers.
   **What this means:** Pricing level may be related to churn and should be assessed alongside service mix and customer profile.

5. **Payment method segment:** Electronic check customers have the highest churn rate (45.3%).
   **What this means:** Payment method can help segment customers for further investigation; it should not be interpreted as a direct cause.

## Cleaning and feature-engineering notes
- Converted whitespace-only `TotalCharges` values to missing and then numeric.
- Found 11 blank/invalid `TotalCharges` values before imputation; filled them using `MonthlyCharges × tenure` (these records have zero tenure).
- Created `TenureGroup` in 12-month bands.
- Created `AvgMonthlySpend = TotalCharges / tenure`; used `MonthlyCharges` when tenure is zero to avoid division by zero.
- Converted exact Yes/No fields and target `Churn` to 1/0. Multi-valued values such as “No internet service” remain categorical.
- The cleaned CSV retains readable categorical columns; one-hot encoding is demonstrated in the notebook.
