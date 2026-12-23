# Ireland's Shift to Electric Cars, 2021–2026 · Power BI Report

**In January–September 2026, more new electric cars were licensed in Ireland than new petrol cars, for the first time in this dataset.**

This Power BI report uses official CSO data on private cars licensed for the first time in Ireland. It shows how the new and second-hand car markets changed between January 2021 and September 2026, and how quickly buyers in each county are moving to electric cars.

![Dashboard](images/dashboard.png)

---

## Business questions

| # | Question | Where it is answered |
|---|----------|----------------------|
| Q1 | How many cars are licensed each year, and how are they split between new and second-hand? | KPI card + Year slicer |
| Q2 | How fast is the electric (BEV) share growing for new cars and for second-hand cars? | KPI cards + "EV share by year" chart |
| Q3 | Which months have the most new cars, and do petrol and electric buyers follow the same pattern? | Monthly line chart |
| Q4 | Which counties are moving to electric cars fastest, and which are slowest? | County bar chart |
| Q5 | How does January–September 2026 compare with the same period in 2025? | YoY KPI card |

## Key findings

1. **Electric overtook petrol in 2026.** From January to September 2026, 33,633 new electric cars were licensed, compared with 23,340 new petrol cars. In 2021 the figures were 8,554 electric and 32,950 petrol.
2. **The EV share of new cars more than tripled.** It rose from 8.4% in 2021 to 19.4% in 2025 and 28.1% in January–September 2026. For second-hand imports the share is much lower but rising quickly: 0.7% in 2021, 5.2% in 2025 and 11.0% in 2026.
3. **The new car market is growing.** New car registrations grew by 5.0% in January–September 2026 compared with the same period in 2025 (119,709 vs 113,963).
4. **Petrol buyers wait for the new number plate, EV buyers less so.** New registrations peak in January and July, when Ireland's registration plate changes (e.g. 251 and 252). In 2025, new petrol registrations were about 7 times higher in January than in October, compared with about 3 times for electric cars. Second-hand imports show no seasonal peak.
5. **EV adoption is highest in the Dublin commuter belt.** In January–September 2026 the EV share of new cars was 41.2% in Wicklow, 36.3% in Kildare and 35.1% in Meath. It was lowest in rural counties: 21.0% in Cavan, 17.4% in Leitrim and 11.0% in Roscommon. Higher incomes, more houses with home charging and shorter driving distances may explain the gap, but this dataset cannot confirm these reasons.

## Data

- **Source:** Central Statistics Office (CSO), table TEM27, *Private Cars Licensed for the First Time*: [data.cso.ie/table/TEM27](https://data.cso.ie/table/TEM27)
- **Period:** January 2021 – September 2026, monthly
- **Granularity:** month × county (26 licensing authorities) × fuel type (7) × car type (new / second-hand)
- **Cleaned file:** [`data/irish_private_cars_clean.csv`](data/irish_private_cars_clean.csv), 25,116 rows × 7 columns

### Data preparation (Python / pandas)
- Removed columns that held only codes or the same value in every row (statistic codes, `UNIT`).
- Gave the remaining columns short names: `CarType`, `Month`, `County`, `Fuel`, `Cars`, `Year`, `MonthName`.
- Removed every total row ("All licensing authorities", "All fuel types", "All Private Cars"), so each car is counted once.
- Filled missing counts with 0.
- Converted the month text (e.g. "2021 January") to a proper date.

Completeness check: 2 car types × 69 months × 26 counties × 7 fuel types = 25,116 rows. No combination is missing.

## Power BI model

- **Fact table `Cars`:** one row per month, county, fuel type and car type.
- **`Date` table:** built in DAX with `CALENDAR` and marked as the date table. It is linked to `Cars[Month]` (one-to-many, single direction). Month names are sorted by month number.

### Measures (DAX)

```DAX
Total Cars       = SUM(Cars[Cars])
New Cars         = CALCULATE([Total Cars], Cars[CarType] = "New")
Second-hand Cars = CALCULATE([Total Cars], Cars[CarType] = "Second-hand")
Electric Cars    = CALCULATE([Total Cars], Cars[Fuel] = "Electric")
Electric Share % = DIVIDE([Electric Cars], [Total Cars])

EV Share New         = CALCULATE([Electric Share %], Cars[CarType] = "New")
EV Share Second-hand = CALCULATE([Electric Share %], Cars[CarType] = "Second-hand")

New Cars Jan-Sep 2025 = CALCULATE([New Cars], 'Date'[Year] = 2025, 'Date'[Month Number] <= 9)
New Cars Jan-Sep 2026 = CALCULATE([New Cars], 'Date'[Year] = 2026, 'Date'[Month Number] <= 9)
New Cars YoY % (Jan-Sep) =
    DIVIDE([New Cars Jan-Sep 2026] - [New Cars Jan-Sep 2025], [New Cars Jan-Sep 2025])
```

**Validation:** yearly totals by car type, and the January 2025 values of every measure, were checked against the pandas results and matched exactly.

## Methodology notes

- **EV share means fully electric (BEV) cars only.** Plug-in hybrids and hybrids are separate fuel categories and are not counted as electric.
- **Denominator:** EV share = electric cars ÷ all cars of the same car type in the same filter context. New and second-hand shares are shown separately, because the combined share hides how much faster the new car market is changing.
- **2026 is a partial year (Jan–Sep).** The year-on-year comparison uses the same nine months of both years.

## Limitations

- These are licensing (first registration) figures, not sales or the total car fleet.
- 2026 covers January to September only, so annual totals for 2026 cannot be compared directly with earlier years.
- Missing values in the source were treated as 0, which may slightly understate some small county and fuel combinations.
- The dataset has no income, housing or charging-point data, so the reasons behind differences between counties are hypotheses.

## Repository structure

```
├── data/
│   └── irish_private_cars_clean.csv   # cleaned dataset (Python output)
├── images/
│   └── dashboard.png                  # report screenshot
├── report/
│   ├── cars_report.pbix               # Power BI Desktop file
│   └── cars_report.pdf                # PDF export of the report
└── README.md
```

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free, Windows).
2. Open `report/cars_report.pbix`.
3. If Power BI cannot find the data, go to **Home → Transform data → Data source settings → Change Source** and point it to `data/irish_private_cars_clean.csv`.

## Tools

Python (pandas) for cleaning · Power BI Desktop (Power Query, DAX, data modelling) for the report

---

**Author:** Anzhelika Ivanova · Data Analytics, ATU
