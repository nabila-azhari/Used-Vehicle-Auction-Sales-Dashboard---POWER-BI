# Used Vehicle Auction Sales Dashboard (Power BI)

An end-to-end Business Intelligence project: raw auction data is profiled, cleaned and validated in Python, modeled as a star schema, and visualized in a 4-page interactive Power BI dashboard covering sales performance, pricing against market value, depreciation, and regional and seller performance.

![Executive Overview](images/01_executive_overview.png)

---

## Business Questions

1. How much revenue and volume does the auction business generate, and how does it trend month to month?
2. Do vehicles sell above or below their market value (Manheim Market Report, MMR)? Which makes and body types deviate the most?
3. How strongly do vehicle age, mileage and condition drive resale price?
4. Which states and sellers contribute the most revenue, and how concentrated is the seller base?

## Dataset

- **Source:** [Vehicle Sales Data (Kaggle)](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data)
- **Size:** 558,837 transactions × 16 columns
- **Period:** Dec 2014 – Jul 2015, US used-vehicle auctions (plus 4 Canadian provinces)
- **Columns:** year, make, model, trim, body, transmission, VIN, state, condition, odometer, color, interior, seller, MMR, selling price, sale date

## Tech Stack

| Stage | Tools |
|---|---|
| Profiling & cleaning | Python, pandas, NumPy, Jupyter Notebook |
| Data modeling | Star schema (CSV), Power BI relationships |
| Calculations | DAX measures and calculated columns |
| Visualization | Power BI Desktop, custom JSON report theme |

## Project Workflow

```
car_prices.csv ──► Profiling ──► Cleaning & validation ──► Feature engineering ──► Star schema (CSV) ──► Power BI model + DAX ──► Dashboard
```

### 1. Data Profiling & Quality Checks
The notebook `car_sales_cleaning.ipynb` checks every column before any change is made. Issues found:

| Issue | Example | Rows / Categories |
|---|---|---|
| Missing values | transmission, body, condition, make/model | 65K / 13K / 12K / ~10K |
| Inconsistent casing | `Sedan` vs `sedan`, `SUV` vs `suv` | body 86 → 45 categories |
| Misaligned (shifted) rows | VIN stored in `state`, `Sedan` in `transmission` | 26 rows |
| Mixed rating scale | `condition` on both 1–5 and 10–49 scales | 70,101 rows |
| Placeholder values | odometer = 999,999; color/interior = `—` | 72 / 41,761 rows |
| Out-of-period records | scattered sales in Jan–Feb 2014 | 207 rows |

### 2. Cleaning & Validation
Every step is recorded in a cleaning log (`output/cleaning_log.csv`):

- Removed 26 shifted rows, 12 unparseable dates, 207 out-of-period records and 4 invalid prices (< $100)
- Merged casing variants by keeping the most frequent spelling (make 96 → 66, model 973 → 851, body 86 → 45)
- Rescaled the 1–5 condition values to a single scale and derived a 1.0–5.0 `condition_rating`
- Replaced placeholders with null/`Unknown` instead of dropping rows
- **Result: 558,837 → 558,588 rows (99.96% retained)**

### 3. Feature Engineering
`vehicle_age`, `price_vs_mmr`, `price_vs_mmr_pct`, and banded columns for age, mileage and condition.

### 4. Star Schema

```
                 dim_date (218)
                      │
dim_vehicle ──── fact_sales ──── dim_seller
  (26,207)       (558,588)        (14,247)
                      │
                 dim_state (38)
```

Before export, the notebook checks referential integrity (every foreign key exists in its dimension), the row count and the revenue total. All checks pass.

### 5. Power BI Model & DAX
- One-to-many relationships with single-direction filtering, and `dim_date` marked as the date table
- Band columns sorted with numeric `*_band_order` columns derived from the underlying values (avoids circular dependencies)
- 14 measures in a dedicated `_Measures` table, for example:

```DAX
Price vs MMR % = DIVIDE ( [Total Revenue] - [Total MMR], [Total MMR] )

Units Above MMR % =
DIVIDE (
    CALCULATE ( [Units Sold], FILTER ( fact_sales, fact_sales[sellingprice] > fact_sales[mmr] ) ),
    [Units Sold]
)

Revenue MoM % = DIVIDE ( [Total Revenue] - [Revenue PM], [Revenue PM] )

Top 10 Seller Share =
DIVIDE (
    CALCULATE ( [Total Revenue], TOPN ( 10, ALL ( dim_seller[seller_name] ), [Total Revenue] ) ),
    CALCULATE ( [Total Revenue], ALL ( dim_seller ) )
)
```

## Dashboard Pages

| Page | What it answers |
|---|---|
| **Executive Overview** | Revenue, units, average price, price vs MMR, monthly revenue trend, Top 10 makes |
| **Pricing vs Market** | Average selling price vs MMR by body type, price vs MMR % for the Top 10 makes |
| **Depreciation** | Average selling price by vehicle age, mileage and condition grade |
| **Region & Seller** | Top 12 states by revenue, Top 15 sellers, seller concentration |

| | |
|---|---|
| ![Pricing vs Market](images/02_pricing_vs_market.png) | ![Depreciation](images/03_depreciation.png) |
| ![Region & Seller](images/04_region_seller.png) | |

## Key Insights

- **$7.60B revenue from ~559K vehicles**, at an average selling price of about **$13.6K**.
- Vehicles sell on average **1.15% below market value (MMR)**, and only **46.7%** of units sell above MMR. All Top 10 makes by revenue sell below MMR, with Dodge furthest below.
- **Age, mileage and condition are strong price drivers.** Prices fall steadily across every age and mileage band. Vehicles graded *Excellent* sell for roughly 4× the price of those graded *Poor*.
- **The 10 largest sellers generate ~26% of revenue**, mostly leasing and finance companies (Ford Motor Credit is the largest). Florida and California lead state revenue.
- **Data quality finding:** some sellers appear under more than one name (e.g. `Nissan Infiniti Lt` vs `Nissan-Infiniti Lt`), so seller-level figures are slightly understated. Fuzzy-matching seller names would be the next step.

## Limitations

- April and July 2015 contain very few records (~1.4K each, compared with 50K–160K in other months). Dips in the monthly trend for those months reflect data coverage, not market demand.
- The data covers US auctions from 2014–2015, so the findings describe that market and are not a forecast.

## Repository Structure

```
├── car_sales_cleaning.ipynb      # profiling, cleaning, star schema, validation
├── Used_Vehicle_Sales_Dashboard.pbix
├── SERA_theme.json               # custom Power BI report theme
├── images/                       # dashboard screenshots
└── README.md
```

> The raw data (`car_prices.csv`) and generated CSVs (`output/`) are not committed because of their size. Download the dataset from Kaggle and run the notebook to regenerate them.

## How to Reproduce

1. Download `car_prices.csv` from Kaggle and place it next to the notebook.
2. Run `car_sales_cleaning.ipynb` (requires `pandas` and `numpy`). This creates the `output/` folder with 5 tables and the cleaning log.
3. Open the `.pbix` in Power BI Desktop and refresh. If you rebuild the report, set *Options → Regional Settings → Locale for import* to **English (United States)** so decimals load correctly.

## Author

**Nabila Putri Azhari**: Informatics, Telkom University
[LinkedIn](https://www.linkedin.com/in/nabila-putri-azhari/) · [GitHub](https://github.com/nabila-azhari)
