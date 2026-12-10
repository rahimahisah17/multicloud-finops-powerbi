# Multi-Cloud FinOps Dashboard (Power BI · FOCUS 1.0)

A multi-cloud FinOps dashboard built in Power BI on the **FinOps Open Cost and Usage Specification (FOCUS)**. It brings AWS, Microsoft Azure, Oracle Cloud and Google Cloud billing data into one model, with validated KPIs for cost, savings, credits, showback and tag compliance.

🔗 **[View the live report](https://app.powerbi.com/view?r=eyJrIjoiOGQ2ZWY5MzItOTNjNS00ZmZlLTk2ODAtYzVmZGMxOTViZGI0IiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9)**

---

## Report pages

### Overview
![Overview](overview.png)

### Showback: who is spending?
![Showback](showback.png)

### Cost drivers: where is the money going?
![Cost Drivers](cost-drivers.png)

### Data QA: can we trust the numbers?
![Data QA](data-qa.png)

---

## What the dashboard answers

- What was billed, and what did the usage really cost after discounts, amortisation and credits?
- How much is being saved against list prices, per provider?
- Which business units, applications, accounts and environments drive the spend?
- Which services and regions are the biggest cost drivers?
- How much spend fails the tagging policy and has no clear owner?

---

## Headline KPIs

| KPI | Value |
|---|---|
| Total Billed Cost | $1,426.92 |
| Total Effective Cost | $914.60 |
| Credits | –$1,189.00 |
| Usage Effective Cost (before credits) | $2,095.60 |
| Savings vs list price | $733.23 |
| Effective Savings Rate | 25.9% |
| Tag Coverage (policy-based) | 69.2% |

> All figures come from a public sample dataset, so the dollar amounts are small. The ratios, breakdowns and method are the focus.

---

## Dataset

**Source:** [FinOps Foundation – FOCUS-Sample-Data](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data) (`FOCUS-1.0/focus_sample_100000.csv.gz`)

An anonymised, public FOCUS 1.0 dataset of 100,000 charge rows:

| Provider | Period |
|---|---|
| AWS | September 2024 |
| Microsoft (Azure) | September 2024 |
| Oracle (OCI) | September 2024 |
| Google Cloud | March 2024 (≈ $0.02 billed, mostly free tier) |

FOCUS gives every provider the same columns (`BilledCost`, `EffectiveCost`, `ListCost`, `ChargeCategory`, `ServiceCategory`, `Tags` …), so one data model and one set of DAX measures work across all clouds.

---

## Tech stack

- **Power BI Desktop**: report and data model
- **Power Query (M)**: data preparation
- **DAX**: measures and calculated date table
- **FOCUS 1.0**: open billing data standard

---

## Data preparation (Power Query)

| Step | Purpose |
|---|---|
| Load CSV with type detection **off** | Prevents type guessing from the first (AWS-only) rows, which breaks other providers' IDs |
| Replace text `"NULL"` with real nulls | Avoids a fake "NULL" category and failed number conversions |
| Typed numbers and dates **using locale en-US** | Consistent decimal and date parsing on any machine |
| `ChargeDate` (date only) | Links each charge to the calendar |
| `ServiceKey` = Provider \| Service | Unique service key across providers |
| `RegionKey` = Provider \| Region | Unique region key; charges without a region get their own member |
| Parse `Tags` JSON into **Application**, **Environment**, **Business Unit** | Enables showback; original `Tags` column kept |
| Label missing tag values `Untagged` | Untagged spend appears as a named category |

All typed columns were validated at **0% errors** with column profiling on the full dataset.

---

## Data model

Star schema with one fact table and four dimensions. All relationships are **many-to-one**, single direction.

```
                 Dim_Date
                    │ Date
                    │
Dim_Service ── ServiceKey ── FOCUS_Costs ── SubAccountId ── Dim_Account
                    │
                    │ RegionKey
                 Dim_Region
```

| Table | Rows | Notes |
|---|---|---|
| `FOCUS_Costs` | 100,000 | Fact table, one row per charge |
| `Dim_Service` | 97 | Provider, service category, service |
| `Dim_Account` | 102 | Sub-account and billing account |
| `Dim_Region` | — | Provider and region ("Global / No region" for unregioned charges) |
| `Dim_Date` | One per day | DAX `CALENDAR` table, marked as date table |

Fact-table keys are hidden, measures live in a dedicated `_Measures` table, and `Month` and `Weekday` sort by their number columns.

---

## Key DAX measures

```DAX
Usage Effective Cost =
CALCULATE(
    [Total Effective Cost],
    KEEPFILTERS(FOCUS_Costs[ChargeCategory] = "Usage")
)

Total List Cost (Adjusted) =
CALCULATE(
    SUMX(FOCUS_Costs, MAX(FOCUS_Costs[ListCost], FOCUS_Costs[EffectiveCost])),
    KEEPFILTERS(FOCUS_Costs[ChargeCategory] = "Usage")
)

Savings = [Total List Cost (Adjusted)] - [Usage Effective Cost]

Effective Savings Rate = DIVIDE([Savings], [Total List Cost (Adjusted)], 0)

Credits =
CALCULATE(
    [Total Effective Cost],
    KEEPFILTERS(FOCUS_Costs[ChargeCategory] = "Credit")
)

Untagged Cost =
CALCULATE(
    [Usage Effective Cost],
    KEEPFILTERS(
        FOCUS_Costs[Application] = "Untagged"
            || FOCUS_Costs[Environment] = "Untagged"
            || FOCUS_Costs[Business Unit] = "Untagged"
    )
)

Tag Coverage % = 1 - DIVIDE([Untagged Cost], [Usage Effective Cost], 0)

Cost Share % =
DIVIDE([Usage Effective Cost], CALCULATE([Usage Effective Cost], ALLSELECTED()))
```

---

## Data validation

Every KPI was stress-tested at provider and charge-category level before the report pages were built. Standard formulas applied to raw FOCUS data produced misleading results, and the model handles each issue explicitly:

| Issue in the source data | Effect on a standard formula | How the model handles it |
|---|---|---|
| Missing or incomplete list prices (Microsoft commitment-covered usage, Oracle usage and adjustments) | Negative savings: Microsoft –3.5%, Oracle –149.7% | Row-level rule: list price = MAX(ListCost, EffectiveCost), so broken rows claim zero savings |
| Credits stored as negative effective cost | Credits counted as "savings" (Oracle 64%, AWS 71%) | Savings and ESR calculated on `Usage` charges only |
| Credits carry no tags | Tag coverage of 471% for AWS | Tag coverage calculated on usage only |
| Tags present but missing required keys | Tag coverage overstated at 96.4% | Policy-based coverage: application, environment **and** business unit required → **69.2%** |
| Google Cloud data is from March 2024 | Trend axis stretched from March to September | Trend chart filtered to September 2024; periods stated in the subtitle |

The **Data QA** page keeps the diagnostic tables behind these checks.

---

## Key findings

1. **Credits reduce effective cost by more than half:** $2,095.60 of usage, minus $1,189.00 in credits, gives $914.60 effective cost.
2. **Savings differ sharply by provider:** AWS saves 32.8% against list price; Microsoft runs at 0% (pay-as-you-go).
3. **AWS spend is concentrated:** Amazon EC2 is $1,373 of AWS's $1,493 usage cost (~92%), almost all in US East (N. Virginia).
4. **One account and one application dominate:** account *Atlas Orion* ($1,407.88) and application *BrightPathMatrix* (59.9% of usage) drive most of the cost.
5. **Non-production outspends production:** dev is 65.6% of usage cost, prod 3.6%, and 30.8% is untagged.
6. **Microsoft usage fails the tagging policy entirely:** 0% policy-compliant tag coverage, $587.28 of usage with no complete owner tags.
7. **AWS usage rises sharply** in the last ten days of September.

---

## Recommendations

- **Schedule dev environments** outside working hours: dev drives 65.6% of usage.
- **Evaluate Azure reservations or a savings plan** for steady workloads (Virtual Machines, Azure SQL Database).
- **Review EC2 for BrightPathMatrix / Atlas Orion**: right-sizing, utilisation and environment mix.
- **Enforce required tags at deployment** (Azure Policy, AWS tag policies), starting with Microsoft resources, and track coverage toward a 95% target.
- **Investigate the late-September AWS increase** for unplanned growth or idle resources.
- **Backfill missing list prices** (e.g. from provider price sheets) so savings aren't understated.

---

## Repository structure

```
├── FinOps-MultiCloud-Dashboard.pbix
├── images/
│   ├── overview.png
│   ├── showback.png
│   ├── cost-drivers.png
│   └── data-qa.png
└── README.md
```

---

## How to open the report

1. Download `FinOps-MultiCloud-Dashboard.pbix` and open it in **Power BI Desktop**.
2. Download `focus_sample_100000.csv.gz` from the [FOCUS-Sample-Data repository](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/tree/main/FOCUS-1.0) and extract it.
3. In Power BI Desktop, go to **Transform data → Data source settings → Change Source**, point it to your extracted CSV, then **Refresh**.

Or open the **[live report](https://app.powerbi.com/view?r=eyJrIjoiOGQ2ZWY5MzItOTNjNS00ZmZlLTk2ODAtYzVmZGMxOTViZGI0IiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9)** in your browser, no install needed.

---

## Author

**Rahimah Sulayman**, Cloud / DevOps / FinOps Engineer
GitHub: [@rahimahisah17](https://github.com/rahimahisah17) · dev.to: [@rahimah_dev](https://dev.to/rahimah_dev/building-a-multi-cloud-finops-dashboard-in-power-bi-with-focus-10-83g)

---

*Data: FinOps Foundation FOCUS 1.0 sample data (anonymised, public). No real organisation's billing data is included.*
