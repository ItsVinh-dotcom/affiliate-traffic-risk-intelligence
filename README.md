# Affiliate Performance & Traffic Risk Intelligence System (AP-TRIS)

**One shared source of truth for an affiliate network: KPI tracking, fraud detection, partner reconciliation, A/B testing, and cohort analysis.**

![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Domain](https://img.shields.io/badge/Domain-Affiliate%20Marketing-blue)
![Data](https://img.shields.io/badge/Data-1M%20simulated%20clicks-brightgreen)

> [!NOTE]
> **All data is simulated.** It is created by `01_data/generate_1m_data.py` (fixed seed = 42, so it can be recreated). Bank and brand names are only used to set the scene. Commission values and approval rates are assumptions, not real numbers from any partner.

---

## The Story in 30 Seconds

> I play the role of a **Data Analyst working between the Campaign team and the Traffic team** of an affiliate network (simulated case).
>
> 1. **Conflict:** The Traffic team wants to cut the TikTok channel because of its low approval rate. The Campaign team gets "junk lead" complaints from banks. Each team uses different numbers.
> 2. **Build the base:** Star schema + SQL + Power BI dashboard → one shared source of numbers for both teams.
> 3. **Investigate:** TikTok's low approval rate comes from **1 fraud publisher**. Looking wider: **5 bot publishers, 41.8 million VND** in wrong commission payments. Without this group, all channels perform the same → **do not cut TikTok**, hold commission on suspicious orders instead.
> 4. **Get the money right:** Reconcile with advertisers using SQL that joins 2 data sources.
> 5. **Next questions:** A/B test a new commission policy (volume goes up, but profit is not proven) and cohort analysis to choose where to recruit publishers (SEO has ~2.3x the LTV of Facebook).

![Dashboard overview](04_powerbi/dashboard_screenshots/page1_overview.png)

*Page 1 of the Power BI dashboard: KPI overview for both teams (simulated data, Aug–Sep 2026). Dashboard labels are in Vietnamese.*

---

## 1. Background: Two Teams, Two Sets of Numbers

An affiliate network sits between two sides:

- **Publishers** (TikTok creators, media buyers, SEO sites, Zalo/Telegram communities...) want more clicks and higher commission.
- **Advertisers** (banks, finance companies, brands) only pay for orders or applications that are **approved**.

Inside the network, two teams look at the same problem from different sides *(simulated case)*:

| Team | Focus | Question for the analyst |
|---|---|---|
| **Traffic** (works with publishers) | Volume, EPC, publisher retention | "TikTok's approval rate is low. Should we cut it?" |
| **Campaign** (works with advertisers) | Approval rate, lead quality, reconciliation | "The bank says our leads are junk. Where do they come from?" |

The analyst's job: give both teams **one shared source of numbers**, find the root cause, and suggest actions.

### Simulated Data Size

| Item | Count |
|---|---|
| Clicks | 1,000,000 |
| Conversions (leads/orders) | 49,006 |
| Publishers | 250 (6 traffic channels, 4 tiers: Bronze / Silver / Gold / Platinum) |
| Offers | 25 (Banking & Finance, Beauty, Health, E-commerce, Apps, Education) |
| Period | 2 months (Aug–Sep 2026) |
| Planted fraud publishers | 5 (used to test the detection rules) |
| Publisher history (for cohorts) | 1,200 registered publishers over 12 months (Oct 2025 – Sep 2026); 250 managed publishers have detailed click data |
| Advertiser reconciliation files | 2 months, used as the second data source for reconciliation |

---

## 2. Building the Base: One Shared Source of Numbers

### 2.1. Data Model (Star Schema)

```mermaid
erDiagram
    dim_publishers ||--o{ fact_clicks : "generates"
    dim_offers ||--o{ fact_clicks : "tracked_on"
    dim_publishers ||--o{ fact_conversions : "earns_payout"
    dim_offers ||--o{ fact_conversions : "earns_revenue"
    fact_clicks ||--o| fact_conversions : "converts_to"

    dim_publishers {
        string publisher_id PK
        string publisher_name
        string traffic_channel
        string tier
        string status
        date join_date
    }
    dim_offers {
        string offer_id PK
        string offer_name
        string vertical
        string payout_model
        string advertiser_name
        numeric advertiser_revenue_vnd
        numeric publisher_payout_vnd
        numeric expected_approval_rate
    }
    fact_clicks {
        string click_id PK
        timestamp click_time
        string publisher_id FK
        string offer_id FK
        string device_type
        string user_ip
    }
    fact_conversions {
        string conversion_id PK
        string click_id FK
        timestamp conversion_time
        string publisher_id FK
        string offer_id FK
        int time_to_convert_seconds
        string status
        string rejection_reason
        numeric advertiser_revenue_vnd
        numeric publisher_payout_vnd
        numeric gross_margin_vnd
    }
```

### 2.2. KPIs

| Metric | Formula | Meaning |
|:---|:---|:---|
| **CR %** | Conversions / Clicks | How well clicks turn into orders |
| **Approval Rate %** | Approved / Conversions | Share of orders approved by the advertiser |
| **Gross Margin** | Advertiser Revenue − Publisher Payout | What the network keeps |
| **Margin %** | Gross Margin / Revenue | Gross profit rate |
| **EPC** | Publisher Payout / Clicks | Average commission per click (publishers compare it with their own CPC cost) |

**Overall results (from simulated data):**

| KPI | Value |
|---|---|
| CR | 4.90% |
| Approval Rate | 61.8% (69.7% without the 5 fraud publishers) |
| Gross revenue | 5.89 billion VND |
| Publisher commission | 4.22 billion VND |
| Gross margin | 1.67 billion VND (28.4%) |
| EPC | ~4,219 VND/click |

### 2.3. SQL (`02_sql/`)

Scripts use **PostgreSQL** syntax and were tested on DuckDB.

| File | What it does |
|---|---|
| `01_schema_setup.sql` | Star schema DDL and indexes |
| `02_kpi_metrics.sql` | Report by offer, publisher ranking (`DENSE_RANK`, `SUM() OVER ()`), channel comparison |
| `03_fraud_detection.sql` | 3 fraud detection rules (see section 3) |
| `04_cohort_analysis.sql` | Publisher cohorts: retention matrix (pivot with `FILTER`), cumulative LTV by channel (`SUM() OVER`) |
| `05_advertiser_reconciliation.sql` | Monthly reconciliation: `FULL OUTER JOIN` network tracking with the advertiser file, classify differences, calculate billable revenue |
| `06_weekly_wow_report.sql` | Weekly report: offer KPIs vs. last week with `LAG()`, auto-flag offers with falling approval rate or profit |

Example: rank publishers by the profit they bring to the network.

```sql
SELECT
    p.publisher_id,
    p.traffic_channel,
    COUNT(conv.conversion_id) AS total_conversions,
    SUM(conv.gross_margin_vnd) AS platform_profit_vnd,
    DENSE_RANK() OVER (ORDER BY SUM(conv.gross_margin_vnd) DESC) AS profit_rank,
    ROUND(SUM(conv.gross_margin_vnd) * 100.0
          / NULLIF(SUM(SUM(conv.gross_margin_vnd)) OVER (), 0), 2) AS profit_contribution_pct
FROM dim_publishers p
JOIN fact_conversions conv ON p.publisher_id = conv.publisher_id
GROUP BY p.publisher_id, p.traffic_channel
ORDER BY profit_rank
LIMIT 20;
```

### 2.4. Power BI Dashboard (`04_powerbi/`)

`dashboard_main.pbip` has 3 pages:

| Page | Audience | Main content |
|---|---|---|
| **1. Overview** | Managers, both teams | 6 KPI cards (revenue, gross margin, margin %, approved orders, approval rate, EPC); daily revenue & profit; by vertical; offer ranking |
| **2. Campaigns & Channels** | Traffic team, Campaign team | **Approval rate by channel, before and after removing fraud**; offer scatter (approval rate × gross margin); offer detail table |
| **3. Fraud Risk** | Campaign team, Accounting | Alert cards (suspected bot leads, flagged publishers, wrong payouts); click-to-form time distribution; rejection reasons; publisher risk score table |

**Page 1 – Overview:** see the image at the top.

**Page 2 – Campaigns & Channels**

![Page 2 – Campaigns & Channels](04_powerbi/dashboard_screenshots/page2_campaign_channel.png)

*Look at: the "before & after removing fraud" column chart. This is where the investigation in section 3 starts.*

**Page 3 – Fraud Risk**

![Page 3 – Fraud Risk](04_powerbi/dashboard_screenshots/page3_risk.png)

*Look at: the 4 alert cards (5,935 suspected bot leads · 12.1% · 5 publishers · 41.8 million VND) and the risk table, with the 5 fraud publishers at the top.*

Layout details: [`04_powerbi/dashboard_wireframe.md`](04_powerbi/dashboard_wireframe.md). All 22 DAX measures: [`04_powerbi/dax_measures.md`](04_powerbi/dax_measures.md).

> All data paths use one Power Query parameter, `DataFolder`. On another computer, go to **Transform data → Edit parameters**, point `DataFolder` to `01_data\lakehouse\`, then click **Refresh**.
>
> The model has a `dim_date` table and converts timestamps to Vietnam time (UTC+7).

---

## 3. Investigation: Is the Low Approval Rate Caused by the Channel or by Fraud?

**Step 1 – The signal.** On the dashboard, TikTok Creator has a 60% approval rate, while Facebook and Telegram/Zalo are around 70%.

![Approval rate by channel, before and after removing fraud](04_powerbi/dashboard_screenshots/zoom_channel_approval.png)

*TikTok and SEO look much lower in the raw numbers (orange), but match the other channels after flagged publishers are removed (blue).*

**Step 2 – Dig deeper.** Split by publisher: one TikTok publisher (`PUB_042`) has an approval rate of only ~4%, and its forms are filled in 1–3 seconds.

**Step 3 – Widen the search with 3 rules** (`02_sql/03_fraud_detection.sql`):

| Rule | Threshold | Result |
|---|---|---|
| Unusual time-to-convert | Form filled in < 5 seconds (real users: median ~22 minutes) | 5,935 leads, all in 1–3 seconds |
| IP cluster | ≥ 3 orders from the same IP in 1 day | Fraud traffic comes from 6 IPs in the `113.161.44.x` range |
| Low approval rate | ≥ 20 orders and Approval Rate < 15% | 5 publishers at ~4–6%, vs. the network average of 61.8% |

All 3 rules point to the same **5 publishers**: `PUB_042`, `PUB_077`, `PUB_091`, `PUB_142`, `PUB_188`. This group makes up ~12% of clicks and 12% of orders. **269 of their orders** still passed approval, which means **41.8 million VND** in wrong commission. The accounting file `accounting_monthly_payout.csv` automatically moves these 5 publishers to `HOLD (FRAUD AUDIT)`.

<table>
<tr>
<td width="50%"><img src="04_powerbi/dashboard_screenshots/zoom_ttc_distribution.png" alt="Click-to-form time distribution"></td>
<td width="50%"><img src="04_powerbi/dashboard_screenshots/zoom_publisher_risk_table.png" alt="Publisher risk score table"></td>
</tr>
<tr>
<td><em>~6,000 orders filled in under 5 seconds, while the 5–60 second range is almost empty. Real people cannot fill a form this fast: this is a bot signal.</em></td>
<td><em>The 5 flagged publishers are at the top, with their suspected bot leads and wrong payouts.</em></td>
</tr>
</table>

**Step 4 – Re-check the first conclusion.** Remove the 5 fraud publishers and compare channels again:

| Channel | Approval rate (all) | Approval rate (fraud removed) |
|---|---|---|
| TikTok Creator | 60.0% | 70.7% |
| SEO Content Hub | 53.3% | 69.0% |
| Google Ads Specialist | 60.8% | 69.5% |
| Facebook Media Buyer | 70.2% | 70.2% |
| Telegram/Zalo Community | 70.2% | 70.2% |
| YouTube Reviewer | 69.4% | 69.4% |

**Conclusion for both teams:**

- **Traffic team:** Do not cut TikTok. The problem is a few specific publishers, not the whole channel.
- **Campaign team:** The "junk leads" come from these 5 publishers. Suggest an automatic payout hold for orders with time-to-convert < 5 seconds, and an audit of publishers with approval rate < 15%.

---

## 4. Getting the Money Right: Advertiser Reconciliation

At the end of each month, approved orders in the network's tracking must match the numbers the advertiser confirms. Only then can the network send invoices and pay commission.

`02_sql/05_advertiser_reconciliation.sql` does this:

- `FULL OUTER JOIN` of the two sources: network tracking and the advertiser's file (`click_id = sub_id`).
- Classifies 5 types of difference: missing at advertiser, missing in tracking, status mismatch, amount mismatch, pending order now approved.
- Separates "pending orders later approved by the bank", to avoid false alarms.

![Reconciliation for September 2026](01_data/exports/reports/recon_2026-09.png)

*Left: number of orders and amount of difference by type. Right: unexplained difference by advertiser; red means over 3% and needs escalation. The chart is created by `recurring_reports.py` together with the Excel file.*

Result for September 2026: unexplained difference of **−2.1%**. The SQL result matches the Python version (`05_pipeline_automation/recurring_reports.py`). The Python script also exports the weekly report and reconciliation file to Excel.

---

## 5. Next Questions from the Two Teams

### 5.1. Traffic team: "Should we switch to tiered commission to increase volume?" → A/B Test (`03_analysis/ab_testing_payout.py`)

**Business question:** If Banking & Finance offers move from fixed commission to tiered commission (base commission -12%, plus a 60,000 VND bonus per order when a publisher passes 30 approved orders/month), does the network make more profit?

**Design:** The policy applies per publisher, so the **unit of randomization is the publisher**, not the click.

| Step | Data | Result |
|---|---|---|
| 1. Baseline | Real (245 publishers, fraud group removed) | Average 21.1 approved orders/publisher/month, std. dev. 38.6 (very skewed) |
| 2. Power analysis | Real | With simple random split: can only detect a lift of ≥ 66% |
| 3. A/A test | Real | Split by **matched pairs of similar publishers**: groups are balanced (p = 0.72), MDE drops a lot |
| 4. Experiment | **Simulated** (group B assumed ~15% more volume) | Volume **+14.1%** (p < 0.001); network profit +14.1% but **not statistically significant** (p = 0.13; 95% CI includes 0) |

![A/B test results](03_analysis/outputs/ab_test_results.png)

*Volume lift is significant (the confidence interval is fully above 0). For network profit, the interval still crosses 0, so there is no conclusion yet.*

**Conclusion:** The policy increases volume, but there is not enough evidence that it increases profit. Do not roll it out yet. Run the test longer or use CUPED (pre-period data) to reduce noise. Decide based on **network profit**, not volume.

### 5.2. Publisher Development team: "Which channel should we recruit publishers from?" → Cohort Analysis (`03_analysis/cohort_retention.py`, `02_sql/04_cohort_analysis.sql`)

**Business question:** Publishers from which channel stay longest and bring the most profit? Where should the Publisher Development team invest?

**Definitions:**

- **Cohort:** publishers grouped by sign-up month.
- **Active:** at least 1 approved order in the month.
- **Logo retention:** % of the cohort still active in month M+k. The base is the full cohort, including publishers who never activated.
- **Revenue retention:** cohort profit in month M+k compared with month M+1 (the first full month).
- **LTV-3:** cumulative profit after 3 months, divided by **every registered publisher**.

![Cohort retention heatmap](03_analysis/outputs/cohort_retention_heatmap.png)

![LTV by recruitment channel](03_analysis/outputs/cohort_ltv_by_channel.png)

*Cumulative profit per registered publisher, M+0 to M+3: SEO leads, Facebook Media Buyer is lowest even though it activates fastest.*

| Channel | Activated | Active at M+3 | LTV-3 / registered publisher |
|---|---|---|---|
| SEO Content Hub | 71% | 59% | 4.26 million VND |
| Google Ads Specialist | 74% | 47% | 3.46 million VND |
| Telegram/Zalo Community | 69% | 38% | 3.19 million VND |
| TikTok Creator | 74% | 47% | 3.10 million VND |
| YouTube Reviewer | 83% | 60% | 2.74 million VND |
| Facebook Media Buyer | 83% | 42% | 1.85 million VND |

**Insights:**

1. **About 24% of publishers sign up but never activate.** Of those who activate, only about 65% are still active at M+3. Two levers: onboarding in the first 30 days, and early retention.
2. **Facebook Media Buyers activate fastest (83%) but have the lowest LTV.** They come fast and leave fast: paid traffic stops as soon as EPC drops. SEO activates slower, but stays longer and has the highest LTV.
3. **Revenue retention > 100% after M+1.** Publishers who stay usually grow their volume, so a retained publisher is worth much more than their first month suggests.
4. **The Dec 2025 cohort has much better retention (51% at M+6).** The reason: 40% of this cohort are managed publishers, vs. about 20% in other cohorts. The difference comes from **cohort mix**, not because "December is better". Separate managed and long-tail publishers before drawing conclusions.

**Data quality note:** 9 publisher-months show activity before the sign-up date. The script reports and removes these rows.

> The 12-month history is simulated (`01_data/generate_publisher_history.py`). Churn rates by channel are **input assumptions** and are written in the script. This section shows the method. Aug–Sep activity of the 250 managed publishers comes from the detailed data.

---

## 6. Summary & Recommendations

| # | Finding | Recommendation | Team |
|---|---|---|---|
| 1 | TikTok's low approval rate comes from 1 fraud publisher, not the channel | Keep the channel; judge channels on data with flagged traffic removed | Traffic |
| 2 | 5 bot publishers, 41.8 million VND paid by mistake | Auto-hold payout for orders < 5 seconds; audit publishers with approval rate < 15% | Campaign, Accounting |
| 3 | Banking & Finance: 40% of clicks but 42.5% of gross margin | Prioritize account management for bank partners | Campaign |
| 4 | Tiered commission increases volume, but higher profit is not proven | Do not roll out yet; run the test longer | Traffic |
| 5 | Facebook activates fast but has the lowest LTV; SEO has ~2.3x the LTV | Judge recruitment channels by LTV, not by sign-up count | Publisher Development |

**Main lesson:** Remove noise (fraud, cohort mix) before drawing conclusions, and decide based on **network profit**, not volume.

---

## Project Structure

```
AP-TRIS/
├── 01_data/                   # Data generators, lakehouse, sources, exports
├── 02_sql/                    # Schema, KPIs, fraud rules, cohorts, reconciliation, weekly report
├── 03_analysis/               # A/B test and cohort analysis (Python) + output charts
├── 04_powerbi/                # PBIP dashboard, screenshots, wireframe, DAX measures
├── 05_pipeline_automation/    # Daily ETL & alerts, recurring Excel reports
├── 06_insights/               # Business insights
├── archive/                   # Personal working notes
└── requirements.txt
```

### Data Layers

Data is organized in 3 layers and saved as **gzip-compressed CSV**. If `pyarrow` is installed, the scripts write Parquet instead.

```text
01_data/
├── lakehouse/
│   ├── bronze/   fact_clicks.csv.gz (1,000,000 rows), fact_conversions.csv.gz (49,006 rows)
│   ├── silver/   dim_publishers, dim_offers, fact_conversions_cleansed (joined with offer info)
│   └── gold/     daily_campaign_kpi (KPI by day × offer), publisher_risk_scoring
├── sources/
│   ├── advertiser_reports/                 monthly reconciliation files from advertisers (2nd data source, simulated)
│   ├── publisher_registry.csv.gz           1,200 registered publishers (for cohorts)
│   └── publisher_monthly_activity.csv.gz   approved orders & profit by publisher × month, 12 months
└── exports/
    ├── accounting_monthly_payout.csv       commission & 10% personal income tax for Accounting
    ├── advertiser_reconciliation_sample.csv  sample reconciliation file for bank partners
    └── reports/                            auto Excel reports: weekly_performance_*.xlsx, monthly_reconciliation_*.xlsx
```

The click table is about 74.6 MB uncompressed. The gzip version is only 16.6 MB (~78% smaller), small enough for GitHub and Power BI.

## Pipeline & Data Quality Checks (`05_pipeline_automation/`)

`daily_etl_and_alert.py` runs 4 steps:

1. **Ingestion:** read data from the Bronze and Silver layers.
2. **Data quality:** check for missing primary keys, approved orders with negative margin, and negative time-to-convert.
3. **Transformation:** aggregate KPIs by day × offer and write them to the Gold layer.
4. **Risk alert:** print alerts for publishers with 5+ suspected bot leads, or an approval rate < 15%.

## How to Run

```bash
pip install -r requirements.txt

# 1. Generate 1 million simulated clicks (written to 01_data/raw/)
python 01_data/generate_1m_data.py

# 2. Build the Bronze / Silver / Gold layers and export files
python 01_data/build_lakehouse.py

# 3. Run the data quality pipeline and risk alerts
python 05_pipeline_automation/daily_etl_and_alert.py

# 4. Generate advertiser reconciliation files (2nd data source) and run recurring Excel reports
python 01_data/generate_advertiser_reports.py
python 05_pipeline_automation/recurring_reports.py              # latest week & month
python 05_pipeline_automation/recurring_reports.py --month 2026-08

# 5. A/B test: power analysis, A/A test, simulated experiment
python 03_analysis/ab_testing_payout.py

# 6. Cohorts: generate 12-month publisher history, then analyze retention & LTV
python 01_data/generate_publisher_history.py
python 03_analysis/cohort_retention.py

# 7. (Optional) Build a SQLite/DuckDB database to run the SQL files
python 01_data/build_database.py
```

## Limitations & Next Steps

- **Data:** All data is simulated. Cohort results reflect the churn assumptions in the generator script; the value of this part is the method.
- **Time zone:** Raw data stores timestamps in UTC. Power BI, reconciliation, and cohort scripts convert to Vietnam time; the KPI and fraud SQL files still use UTC.
- **Risk definition:** Python, SQL, and DAX use different thresholds. Next step: combine them into one weighted risk score.
- **Accounting file `accounting_monthly_payout.csv`:** currently adds up both months and uses tracking data. The monthly payout table, based on advertiser-confirmed orders, is in `monthly_reconciliation_<month>.xlsx`.
- **Pipeline:** currently reprocesses all data on every run. Next step: run on a schedule, process only new data (incremental), and send alerts by email/Slack.
