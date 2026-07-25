# 📊 Loan Performance & Default Risk Dashboard (#Gbese)

An interactive analytics project evaluating loan disbursement, default rates, and risk factors to optimize lending portfolio profitability.

![Loan Performance Dashboard](screenshot/dashboardpng)

---

## 📌 Executive Summary

This project analyzes **22,593 loans** disbursed across **4,368 customers** to identify critical default drivers and assess overall portfolio health. Despite generating an **Expected Margin of 16%**, the portfolio experienced a severe **Net Profit/Loss of -19%** due to a high **Default Rate of 22%** and significant **Principal Loss (₦14,720,000)**.

---

## 📈 Key Performance Indicators (KPIs)

| Metric | Value | Insight |
| :--- | :--- | :--- |
| **Total Disbursed** | ₦77,790,000 | Total value of capital issued. |
| **Expected Return** | ₦92,852,225.70 | Projected gross revenue. |
| **Expected Margin** | 16% | Target profit percentage prior to defaults. |
| **Profit Earned** | ₦11,878,750.70 | Realized earnings from successful repayments. |
| **Default Rate** | **22%** | High risk factor across portfolio categories. |
| **Principal Loss** | **₦14,720,000** | Capital unrecovered due to default. |
| **Net Profit/Loss** | **-19%** | Overall margin eroded by non-performing loans. |

---

## 🔍 Key Findings & Insights

### 1. Risk Driver: Employment Status
* **Permanent employees** exhibit the highest overall default volume, followed closely by **informal workers** (no specified employment status).
* **Contract** and **Retired** individuals demonstrated the lowest default rates.

### 2. Risk Driver: Loan Terms & Volumes
* **30-Day Loans** dominate volume (**16,100 loans** approved out of 22,593), yet they carry the highest proportion of defaults.
* **60-Day Loans** follow (**2,754 approved**), whereas **90-day terms** show significantly lower probability of default.

### 3. Risk Driver: Demographics & Bank Accounts
* **Young Adults (< 25 years)** represent the highest risk demographic with a **30% default rate**, compared to **Elderly (46+)** at **~21%**.
* **Access Bank** borrowers recorded a **24% default rate** (₦5.51M volume), outperforming **GTBank** on risk despite GTBank holding the largest loan volume (₦21.65M at **22% default rate**).
* Borrowers with **Savings Accounts** accounted for **₦39.76M** in approved loans, defaulting at **24%**.

---

## 💡 Recommendations & Action Plan

1. **Tighten Underwriting for Short-Term Loans:** Re-evaluate credit scoring for 30-day term applications to mitigate volume-heavy defaults.
2. **Age-Based Risk Mitigation:** Implement stricter credit limits or require additional guarantors for applicants under 25 years of age.
3. **Employer Verification:** Restructure default recovery mechanisms targeting permanent employees, as job security has not correlated with higher repayment rates in this portfolio.
4. **Bank Partner Audits:** Investigate credit profile differences among Access Bank account holders to reduce their 24% default exposure.

---

## 🛠️ Tools & Data Source

* **Tools Used:** Power BI / Data Visualization Tool, Excel / SQL (Data Prep)
* **Dataset Period:** July 2017 *(Fictional/educational dataset)*
