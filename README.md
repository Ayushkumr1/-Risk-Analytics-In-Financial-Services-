<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:065F46,100:10B981&height=170&section=header&text=Credit%20Risk%20Analytics&fontSize=40&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Minimizing%20Consumer%20Finance%20Default%20Risk%20with%20EDA&descAlignY=62&descSize=16" width="100%" alt="Credit Risk Analytics Banner" />

<a href="https://github.com/Ayushkumr1/-Risk-Analytics-In-Financial-Services-">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=34D399&center=true&vCenter=true&width=640&lines=307,511+Loan+Applications+%2B+1.67M+Previous+Records;Distribution-Aware+Imputation+Retained+1.6M+Rows;Balancing+Type+I+%26+Type+II+Lending+Risk" alt="Typing SVG" />
</a>

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Records-1.98M%20Total-10B981?style=flat-square" alt="1.98M Records" />
  <img src="https://img.shields.io/badge/Retained-1.6M%20Rows-238636?style=flat-square" alt="1.6M Retained" />
  <img src="https://img.shields.io/badge/Domain-Financial%20EDA-0F766E?style=flat-square" alt="Financial EDA" />
  <a href="https://ayushkumr1.github.io/-Risk-Analytics-In-Financial-Services-/"><img src="https://img.shields.io/badge/Live%20Interactive%20Demo-GitHub%20Pages-238636?style=flat-square&logo=githubpages&logoColor=white" alt="Live Interactive Demo" /></a>
</p>

</div>

---

## Project Overview

In consumer banking and financial services, loan approval is a high-stakes balance between **risk and opportunity**. This case study applies structured **Exploratory Data Analysis (EDA)** to consumer loan applications and historical borrower records to uncover the **driver variables behind loan defaults** — helping lenders deny high-risk loans or price interest rates accurately to minimize financial loss.

---

## The Risk Trade-Off

| Risk Type | Scenario | Business Impact |
| :--- | :--- | :--- |
| **Type I Error** | Approving an applicant who later defaults | Direct **financial loss** |
| **Type II Error** | Rejecting an applicant who would have repaid | **Opportunity / revenue loss** |

**Objective:** Isolate statistically meaningful borrower and credit-history patterns that optimize this decision matrix.

---

## Datasets & Scale

Linked via `SK_ID_CURR`:

| Dataset | Rows | Contents |
| :--- | :---: | :--- |
| **Application Data** | `307,511` | Client demographics, income, housing, and target default indicator |
| **Previous Application Data** | `1,670,000` | Prior loan history (Approved, Refused, Cancelled) |

---

## Data Cleaning & Imputation Strategy

Instead of blindly filling missing values with zeros or dropping incomplete rows, every column was handled according to its **distribution and business meaning**:

- **High-Missingness Removal (`>50%` nulls):** Dropped noisy columns (e.g., `AMT_DOWN_PAYMENT`, `RATE_INTEREST_PRIMARY`) following the standard `40–50%` imputation-bias cutoff.
- **Distribution-Aware Imputation:**
  - `AMT_ANNUITY` → **Mean** (normal distribution)
  - `AMT_GOODS_PRICE` → **Median** (skewed distribution)
  - `CNT_PAYMENT` → **Median** (robust against outliers)
  - `NAME_TYPE_SUITE` → **Mode** (categorical variable)

> **Impact:** Retained **1.6 million rows** of historical borrower context for univariate, bivariate, and segmented default analysis.

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## Repository Contents

```text
-Risk-Analytics-In-Financial-Services-/
├── risk-analytics-in-banking-financial-services-1.ipynb
├── Risk Analysis
└── README.md
```

---

## Key Takeaway

Data cleaning isn't just preprocessing — **it's a business decision**. Strategic imputation preserved `1.6M` rows of borrower behavior, enabling far richer default-risk profiling than naive row dropping.

Built by **[Ayush Kumar](https://github.com/Ayushkumr1)**.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:10B981,100:0D1117&height=100&section=footer" width="100%" alt="Footer Wave" />
