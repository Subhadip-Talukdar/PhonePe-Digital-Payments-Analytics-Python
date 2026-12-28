# PhonePe Digital Payments Analytics (2018 Q1 – 2026 Q2)

**Tools & Libraries:** Python (`pandas`, `numpy`, `plotly`, `scipy`) · Google Colab & Kaggle

**Dataset:** [PhonePe Pulse](https://github.com/PhonePe/pulse) official aggregates (CDLA-Permissive-2.0) — 36 states/UTs, \~780 districts, 2018 Q1 to 2026 Q2

**Column Profile:** [`DATA_PROFILE.md`](DATA_PROFILE.md)

## 1. Project Overview

PhonePe is one of India's largest UPI payment platforms. This project analyzes how digital payments evolved across India between 2018 and mid-2026—examining national growth, the shift from person-to-person (P2P) to merchant (Retail) payments, geographic concentration at the state and district levels, Average Transaction Value (ATV) trends, merchant onboarding gaps, COVID-19 impact, and quarterly seasonality.

## 2. Business Questions

1. How fast have transaction value and count grown? What is the CAGR?

2. How has the mix shifted between P2P, Retail (merchant) and Utility payments?

3. Which states and districts dominate? Which are growing fastest?

4. How does Average Transaction Value (ATV) differ by state, and how is it trending?

5. Where are users high but merchants low (onboarding opportunity)?

6. What was the COVID-19 effect, and is there quarterly seasonality?

## 3. Dataset Summary

The analysis uses 9 CSV files originally uploaded from a local machine in Google Colab (`from google.colab import files; uploaded = files.upload()`) and read directly with `pandas.read_csv()`. In the Kaggle version of the notebook, the same 9 CSV files are loaded from `/kaggle/input/datasets/subhadiptalukdar/phonepe-digital-payments-analytics/`:

| Dataset | Rows | Columns | Grain | Key Columns | 
| ----- | ----- | ----- | ----- | ----- | 
| `aggregated_transaction.csv` | 3,671 | 5 | State × Quarter × Type | `state`, `year`, `quarter`, `transaction_type`, `count` | 
| `aggregated_user.csv` | 1,224 | 4 | State × Quarter | `state`, `year`, `quarter`, `registered_count` | 
| `aggregated_merchant.csv` | 1,178 | 4 | State × Quarter | `state`, `year`, `quarter`, `registered_count` | 
| `map_transaction.csv` | 26,616 | 6 | District × Quarter | `state`, `year`, `quarter`, `district`, `count`, `amount` | 
| `map_user.csv` | 26,622 | 5 | District × Quarter | `state`, `year`, `quarter`, `district`, `registered_count` | 
| `map_merchant.csv` | 24,737 | 5 | District × Quarter | `state`, `year`, `quarter`, `district`, `registered_count` | 
| `top_transaction.csv` | 10,200 | 6 | Top-10 Districts | `state`, `year`, `quarter`, `level`, `entity`, `count` | 
| `top_user.csv` | 10,200 | 6 | Top-10 Districts | `state`, `year`, `quarter`, `level`, `entity`, `registered_count` | 
| `top_merchant.csv` | 9,732 | 6 | Top-10 Districts | `state`, `year`, `quarter`, `level`, `entity`, `registered_count` | 

## 4. Repository Structure

```
phonepe-digital-payments-analysis/
├── Data/
│   ├── aggregated_transaction.csv
│   ├── aggregated_user.csv
│   ├── aggregated_merchant.csv
│   ├── map_transaction.csv
│   ├── map_user.csv
│   ├── map_merchant.csv
│   ├── top_transaction.csv
│   ├── top_user.csv
│   └── top_merchant.csv
│
├── Cleaned Data/
│   ├── clean_agg_trans.csv
│   ├── clean_agg_user.csv
│   ├── clean_agg_merch.csv
│   ├── clean_map_trans.csv
│   ├── clean_map_user.csv
│   ├── clean_map_merch.csv
│   ├── clean_top_trans.csv
│   ├── clean_top_user.csv
│   └── clean_top_merch.csv
│
├── Notebooks/
│   ├── phonepe-digital-payments-data-analytics_Colab.ipynb
│   └── phonepe-digital-payments-data-analytics_Kaggle.ipynb
│
├── DATA_PROFILE.md
└── README.md
```

* **`Data/`**: Raw flattened CSV datasets uploaded locally in Google Colab (and mirrored in Kaggle inputs).

* **`Cleaned Data/`**: All 9 cleaned, standardized, and validated CSV outputs exported from the notebook, ready for dashboarding.

* **`Notebooks/`**: Contains both versions of the analysis notebook:
  * `phonepe-digital-payments-data-analytics_Colab.ipynb`: End-to-end Google Colab notebook (local upload, cleaning, EDA, validation tests, and CSV export).
  * `phonepe-digital-payments-data-analytics_Kaggle.ipynb`: Kaggle-adapted version reading from `/kaggle/input/...` and saving outputs to `/kaggle/working/`.

* **`DATA_PROFILE.md`**: Column-level schema and metadata profile for the PhonePe Pulse tables.

* **`README.md`**: Project overview, business questions, methodology, validation summary, key findings, and recommendations.

## 5. Data Cleaning & Preparation

All 9 DataFrames were stored in a unified dictionary (`datasets`) and cleaned systematically:

* **Schema Drift Check:** Verified and dropped all-empty columns via `dropna(axis=1, how='all')` (0 columns dropped across all 9 files) and confirmed that `amount` (₹) resides exclusively in `map_trans`.

* **State Name Standardization:** Converted URL slugs (e.g., `andhra-pradesh` → `Andhra Pradesh`) using `.str.replace('-', ' ').str.title()` and added a `state_geojson` column mapping special names (`Delhi` → `NCT of Delhi`, `Jammu & Kashmir` → `Jammu and Kashmir`, `Andaman & Nicobar Islands` → `Andaman and Nicobar`, `Dadra & Nagar Haveli And Daman & Diu` → `Dadra and Nagar Haveli and Daman and Diu`) for seamless GeoJSON alignment (36 unique states/UTs).

* **District & Entity Cleaning:** Stripped trailing `" district"` text and standardized casing across `map_*` (`district`) and `top_*` (`entity`) tables.

* **Time Period Indexing:** Built a quarterly `pd.PeriodIndex` (`freq='Q'`) spanning `2018Q1` to `2026Q2`.

* **Partial-Year Handling:** Flagged `is_full_year = year <= 2025` so YoY and CAGR calculations exclude partial 2026 data (Q1–Q2 only).

* **Late Merchant Series Note:** Identified 3 states/UTs whose merchant data starts in 2019 (`Andaman & Nicobar Islands`, `Lakshadweep`, `Mizoram`); user vs. merchant comparisons therefore begin in 2019.

* **Duplicate & Gap Audit:** Confirmed `0` duplicate rows in `map_trans` (`['state', 'year', 'quarter', 'district']`) and `0` states with missing quarter gaps.

* **Unit Conversion & Derived KPIs:**

  * Converted `amount` to **₹ Lakh Crore** (`amount / 1e12`). Total 2025 value: **₹155.38 Lakh Crore**.

  * Computed **ATV** (`amount / count`), **Users per Merchant** (2026 Q2 snapshot), and **2024 → 2025 YoY % Growth** by state.

## 6. Exploratory Data Analysis (EDA)

Interactive visualizations were generated using **Plotly Express** (`template='plotly_white'`):

* **Growth & Ticket Size:** Quarterly transaction value (log scale) and ATV trend line (2018 Q1 – 2026 Q2), plus 2018–2025 Value CAGR (**91.8%**).

* **Transaction Mix:** 100% stacked area chart showing yearly share of transaction count across **P2P**, **Retail**, and **Utility**.

* **Geography (2025 Full Year):**

  * Horizontal bar chart of the **Top 10 States by Value**.

  * Horizontal bar chart of the **Top 10 Districts by Value** (colored by state) and concentration share (**18.1%**).

  * **Top 30 Districts Treemap** (`state` → `district`).

  * **State YoY Growth (2024 → 2025)** bar chart across all 36 states/UTs.

  * **Top 15 States by ATV (2025)**.

* **Users vs. Merchants:** National quarterly trend line (2019 Q1 – 2026 Q2) and bar chart of the **Top 10 Under-Served States** by `users_per_merchant` (2026 Q2).

* **Events & Seasonality:** Zoomed-in **COVID-19 Impact** line chart (2019 Q1 – 2021 Q4) and **Average Share of Annual Value by Quarter** (2021–2025).

## 7. Data-Validation & Statistical Tests

### A. Data-Validation Tests

All 4 automated reconciliation and integrity checks passed:

| # | Test | Result | Status |
| --- | --- | --- | --- |
| 1 | Row counts match expected dataset profile | All 9 tables match (`3,671` / `26,616` / …) | **PASS** |
| 2 | District sum (`map_trans`) = State total (`agg_trans`) by count | 1,224 state-quarters checked, **0 mismatches** | **PASS** |
| 3 | No negative transaction counts or amounts | **0 rows** | **PASS** |
| 4 | No missing quarter gaps per state from first appearance | **0 states** with gaps | **PASS** |

### B. Statistical Hypothesis Tests

Executed in Python using `scipy.stats` on the cleaned dataset:

| # | Test | Key Metric / Result | p-value | Conclusion |
| --- | --- | --- | --- | --- |
| 1 | **Mann-Whitney U Test** — North-East vs. Rest of India (2024 → 2025 YoY %) | NE Median: **29.2%** vs. Rest Median: **18.7%** | `6.21e-06` | **Reject H₀** — NE grows significantly faster |
| 2 | **One-Way ANOVA** — Quarterly Seasonality (2021–2025 avg. share of annual value) | Q1: **21.6%**, Q2: **24.0%**, Q3: **25.8%**, Q4: **28.6%** | `9.28e-06` | **Reject H₀** — Significant quarterly seasonality |
| 3 | **Spearman Correlation** — ATV vs. Users per Merchant (2025) | `rho = 0.28` | `0.09` | **No significant relationship** |
| 4 | **Log-Linear Trend Regression** — Quarterly Value (2018–2025) | `R² = 0.919`, Implied Annual Growth: **91.4%** | — | Strong exponential growth fit |

## 8. Key Findings

### 1. Explosive Growth & CAGR

* **Transaction Value:** Grew from **₹1.6 Lakh Crore (2018)** to **₹155.4 Lakh Crore (2025)** — a **91.8% CAGR** over 7 full years. A log-linear trend regression across 2018–2025 confirms a strong exponential fit (**R² = 0.919**, implied annual growth rate of **91.4%**). H1 2026 (Q1 + Q2) alone reached **~₹88.9 Lakh Crore** (Q1: ₹43.45L Cr, Q2: ₹45.50L Cr).
* **Transaction Count:** Grew from **~1.1 billion (2018)** to **~128.5 billion (2025)** (~97% CAGR), driven by widespread everyday UPI adoption.

### 2. Shift Toward Merchant (Retail) Payments

* **Retail (merchant)** payments became the dominant share, rising from **49.3% (2018)** to **61.9% (2025)** and **63.2% (2026 H1)**.
* **P2P** share steadily declined from **47.3% (2018)** to **32.0% (2025)** and **31.2% (2026 H1)**.
* **Utility** peaked during the pandemic at **14.9% (2021)** (lockdown bill payments) before normalizing to **6.0% (2025)** and **5.5% (2026 H1)**.

### 3. Geographic Dominance & Fastest-Growing States

* **Top 5 States by Value (2025):** Maharashtra (**₹18.25L Cr**), Karnataka (**₹17.95L Cr**), Telangana (**₹16.92L Cr**), Andhra Pradesh (**₹15.26L Cr**), and Uttar Pradesh (**₹13.57L Cr**).
* **Top Districts & Concentration (2025):** The **top 10 districts** account for **18.1%** of India's total transaction value. **Bengaluru Urban** leads by a wide margin (**₹7.92L Cr**), followed by **Pune** (**₹3.62L Cr**), **Rangareddy** (**₹3.50L Cr**), **Medchal Malkajgiri** (**₹3.12L Cr**), and **Jaipur** (**₹2.67L Cr**).
* **Fastest-Growing States (2024 → 2025 YoY):** Growth is concentrated in the North-East and island UTs — **Meghalaya (+42.8%)**, **Manipur (+39.6%)**, **Lakshadweep (+34.5%)**, **Assam (+30.7%)**, and **Arunachal Pradesh (+30.2%)**. Large mature markets such as **Rajasthan (+13.0%)** and **Tamil Nadu (+15.6%)** grew more modestly. A **Mann-Whitney U test** confirms the North-East grows significantly faster than the rest of India (**median 29.2% vs. 18.7%**, `p = 6.21e-06`).

### 4. Average Transaction Value (ATV) Trends

* **National Trend:** Quarterly ATV rose from **₹1,232 (2018 Q1)** to a peak of **₹1,907 (2020 Q3)**, then steadily declined to **₹1,189 (2025 Q4)** and **₹1,177 (2026 Q2)** — signaling a shift from occasional high-value transfers to frequent small-ticket daily purchases.
* **By State (2025):** Higher-ticket transactions are concentrated in North-Eastern states, border UTs, and select southern markets — led by **Manipur (₹1,719)**, **Ladakh (₹1,690)**, **Nagaland (₹1,479)**, **Andhra Pradesh (₹1,451)**, and **Mizoram (₹1,396)**.

### 5. Users vs. Merchants & Onboarding Gaps

* As of **2026 Q2**, India has **~711.7M registered users** and **~50.7M registered merchants** (~14 users per merchant nationally).
* The highest **users-per-merchant ratios** (largest onboarding gaps) are in **Ladakh (93.8)**, **Lakshadweep (49.2)**, **Sikkim (42.5)**, **Andaman & Nicobar Islands (38.1)**, and **Meghalaya (37.7)**, making them prime targets for QR and offline merchant acquisition.
* **ATV vs. Merchant Density:** A **Spearman correlation** between 2025 ATV and `users_per_merchant` shows no statistically significant relationship (`rho = 0.28`, `p = 0.09`), indicating that merchant onboarding gaps are not simply driven by higher or lower ticket sizes.

### 6. COVID-19 Impact & Quarterly Seasonality

* **COVID-19 Effect:** Transaction value flattened briefly between **2020 Q1 (₹2.70L Cr)** and **2020 Q2 (₹2.65L Cr)** during the initial lockdown, then surged **+47.5% in 2020 Q3 (₹3.91L Cr)** and **+38.3% in 2020 Q4 (₹5.40L Cr)** as digital payments accelerated.
* **Quarterly Seasonality (2021–2025 avg.):** Value consistently climbs through the calendar year, with **Q4 carrying ~28.6%** of annual value compared to **Q1 at ~21.6%** (Q2: ~24.0%, Q3: ~25.8%). A **one-way ANOVA** confirms this seasonality is statistically significant (`p = 9.28e-06`), reflecting both festive-season spending and underlying growth momentum.

## 9. Recommendations

1. **Prioritize Merchant Onboarding in Under-Served Regions:** Focus QR deployment and merchant acquisition in **Ladakh**, **Lakshadweep**, **Sikkim**, **Andaman & Nicobar Islands**, and the **North-East**, where users outnumber merchants by 25–94 to 1 — independent of ticket size (`Spearman p = 0.09`).
2. **Capture North-East Growth Momentum:** Pair regional-language campaigns with offline merchant incentives in the North-East (statistically faster YoY growth at **29.2% median vs. 18.7%**, `p = 6.21e-06`), led by **Meghalaya**, **Manipur**, **Assam**, and **Arunachal Pradesh**.
3. **Monetize Small-Ticket Retail Volume:** With Retail at 63%+ share and ATV under ₹1,200, prioritize high-frequency merchant products (soundboxes, UPI credit, micro-lending).
4. **Defend High-Value Metro Hubs:** **Bengaluru Urban**, **Pune**, and the **Hyderabad/Rangareddy/Medchal** belt drive disproportionate value—invest in retention and value-added analytics/credit tools for these merchants.
5. **Scale for Confirmed Q4 Festive Peaks:** Because quarterly seasonality is statistically significant (`ANOVA p = 9.28e-06`), align infrastructure capacity, liquidity planning, and promotional budgets around **Q4 (~28.6% of annual value)**.

## 10. Deliverables & Outputs

* **Notebooks (in `Notebooks/`):**

  * `Notebooks/phonepe-digital-payments-data-analytics_Colab.ipynb` (Google Colab version)

  * `Notebooks/phonepe-digital-payments-data-analytics_Kaggle.ipynb` (Kaggle version)

* **Cleaned CSV Outputs (9 files in `Cleaned Data/`):**

  * `clean_agg_trans.csv` (3,671 rows)

  * `clean_agg_user.csv` (1,224 rows)

  * `clean_agg_merch.csv` (1,178 rows)

  * `clean_map_trans.csv` (26,616 rows)

  * `clean_map_user.csv` (26,622 rows)

  * `clean_map_merch.csv` (24,737 rows)

  * `clean_top_trans.csv` (10,200 rows)

  * `clean_top_user.csv` (10,200 rows)

  * `clean_top_merch.csv` (9,732 rows)
