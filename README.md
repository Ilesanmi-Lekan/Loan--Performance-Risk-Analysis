# 📊 Loan Performance & Default Risk Dashboard (#Gbese)

An interactive analytics project evaluating loan disbursement, default rates and risk factors in a lending portfolio.

![Loan Performance Dashboard](LoanDefault.png)

---

## 📌 Executive Summary

This project analyses **4,368 loans** worth **₦77.79m**, one for each of 4,368 customers, to identify default drivers and assess portfolio health. Interest was expected to make up **16%** of the total amount due. However, a **22% default rate** led to **₦14.72m in principal losses** and a **net loss of ₦2.84m**, equal to 19% of expected interest or 3.7% of the amount disbursed.

---

## 📈 Key Performance Indicators

| Metric | Value | Meaning |
| :--- | :--- | :--- |
| **Total Disbursed** | ₦77,790,000 | Capital issued |
| **Total Amount Due** | ₦92,852,225.70 | Principal plus expected interest |
| **Expected Interest** | ₦15,062,225.70 | 16% of total amount due |
| **Interest Earned** | ₦11,878,750.70 | Interest from repaid loans |
| **Default Rate** | **22%** | 952 of 4,368 loans |
| **Principal Loss** | **₦14,720,000** | Principal on defaulted loans |
| **Net Loss** | **₦2,841,249.30** | Interest earned minus principal loss |

---

## 🔍 Key Findings

### 1. Employment Status
* **Permanent employees** had the most defaults (481), with a 21% default rate.
* **Informal workers** had 389 defaults and a higher rate of 24%.
* **Students** had the highest rate at 27%, based on only 111 loans.
* **Contract** and **Retired** groups are too small (5 loans combined) to draw conclusions.

### 2. Loan Terms

| Term | Loans | Default Rate |
| :--- | :--- | :--- |
| 15 days | 919 | 23% |
| 30 days | 3,129 | 22% |
| 60 days | 288 | 23% |
| 90 days | 32 | 19% |

Default rates are similar across terms. The 90-day sample is too small for a firm conclusion.

### 3. Age, Banks and Account Type
* **Young Adults (21–25)** had the highest default rate of any age group at **30%**, compared with about **18%** for the Elderly (46+). Age group was missing for 1,099 records.
* **Access Bank** customers defaulted at **24%** (₦5.51m disbursed), compared with **22%** for GTBank, which had the largest volume (₦21.65m).
* **Savings account** holders received **₦39.76m** and defaulted at **24%**.

---

## 💡 Recommendations to Test

1. **Review 30-day loan checks:** they account for most loans, so improvements there could have the largest effect.
2. **Investigate younger borrower risk:** test affordability checks and smaller starting limits, subject to fairness and legal review.
3. **Strengthen repayment follow-up:** include salaried borrowers, as permanent employment did not prevent defaults.
4. **Monitor segments before acting:** look further into informal workers and savings account holders.

---

## 🛠️ Tools & Data Source

* **Tools Used:** Microsoft Excel (Power Query, Pivot Tables, Dashboard)
* **Dataset Period:** July 2017 *(fictional/educational dataset)*
