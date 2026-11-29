# German Underground Gas Storage, Weather & Power Generation Analysis (2026)

This project looks at how winter temperatures, wind speeds, and gas-fired electricity generation affected Germany's underground natural gas storage between **January 1 and September 30, 2026** (**273 European Gas Days**).

I built this pipeline to work with multi-source energy data across **Python, SQLite, Excel, and Power BI** focusing on gas-day time alignment, statutory refill math, and the link between cold, low-wind weather and power-sector gas demand.

![Storage Security Dashboard](dashboard_preview.png)

---

## Data Sources

In European energy markets, gas and electricity are tightly linked—especially in winter when low wind output forces gas-fired power plants to ramp up at the exact same time residential heating demand peaks. To analyze that relationship, I combined three public datasets:

* **Gas Storage (GIE AGSI+):** Daily German working gas inventory (`TWh`), fill level (`%`), and daily injection and withdrawal flows (`GWh/d`).
* **Weather (Open-Meteo API):** Hourly 2m temperature (`°C`) and 10m wind speed (`km/h`) pulled via REST API for central Germany (`51.16° N, 10.45° E`).
* **Power Generation (Bundesnetzagentur / SMARD.de):** Hourly gas-fired and renewable electricity generation across Germany.

---

## What I Built & Achieved

1. **Gas-Day Alignment & Feature Engineering (`Python`, `Pandas`, `NumPy`):**
   * European gas markets operate on a **06:00–06:00 CET Gas Day**, whereas electricity data uses a **00:00–24:00** calendar day. Before aggregating hourly power and weather records to daily totals, I shifted timestamps by `-6 hours` so each gas day matched the exact 24-hour physical delivery window.
   * Converted hourly temperatures into daily **Heating Degree Days** (`HDD = max(0, 18 - T_avg)`) and classified each day into three operating regimes (`Refill Season`, `Heating Load (Windy)`, and `Peak Drawdown (Cold & Calm)`).
   * Built automated validation checks before export to verify continuous daily coverage (`273` days), zero missing values, and physical bounds on storage fill percentages.

2. **Relational SQL Modeling & Refill Scenarios (`SQLite`):**
   * Stored the cleaned gas, weather, and power tables in a local SQLite database and joined them on `gas_day`.
   * Used CTEs (`WITH`) and window functions (`LAG()`, 7-day rolling averages) to measure daily drawdown swings and model how fast Germany needed to inject gas after September 30 to meet statutory winter storage targets under the German Energy Industry Act (*EnWG*).

3. **Reporting & Star Schema BI (`Excel` & `Power BI`):**
   * Exported a 4-sheet Excel summary workbook (`openpyxl`) covering monthly balances, weather regimes, and autumn refill scenarios.
   * Built a 2-page Power BI report backed by a 3-table Star Schema (`fact_daily_market`, `dim_calendar`, `dim_demand_condition`) with custom DAX measures (`LASTNONBLANKVALUE`, `CALCULATE`, `DIVIDE`) so storage fill levels, refill deficits, and weather regime averages update dynamically with slicers.

---

## Key Findings

### 1. Winter Storage Drawdown & Autumn Refill Deficit
Heavy winter withdrawals drained **91.13 TWh** from German storage across January (**-61.50 TWh**) and February (**-29.63 TWh**), pushing fill levels down to a winter low of **20.46%** in February (with peak single-day withdrawals reaching **3,106.4 GWh/d**).

From March through September, seven months of net injections (**+91.12 TWh**) restored inventory to **58.03% (143.63 TWh)** by September 30. That still left a **54.39 TWh deficit** below Germany's 80% EnWG November 1 statutory target (**198.02 TWh**) requiring October injections to run at **3.6x** the average summer pace to close the gap on time.

| Pre-Winter Storage Target | Target Inventory (TWh) | Deficit from Sep 30 (TWh) | Required Pace (GWh/d) | Multiple vs. Summer Pace | Est. LNG Cargoes (~1 TWh) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **80% EnWG Target by Nov 1 (31 days)** | 198.02 | 54.39 | 1,754.4 | 3.6x | ~54 |
| **85% Buffer by Nov 1 (31 days)** | 210.40 | 66.76 | 2,153.7 | 4.4x | ~67 |
| **90% Buffer by Dec 1 (61 days)** | 222.77 | 79.14 | 1,297.4 | 2.6x | ~79 |

### 2. Cold Weather & Low-Wind Power-Sector Coupling
Across all cold days (`HDD > 12`), residential and industrial heating drove heavy net storage withdrawals averaging **1,245–1,281 GWh/d**. However, power-sector gas burn depended heavily on wind speeds:

* On cold days when wind speeds fell below **15 km/h** (**66 days**), gas-fired electricity generation jumped from **206.07 GWh/d** (on windy cold days) to **278.34 GWh/d** a **+35% increase** (**+72.27 GWh/d**).
* Sustained over a 30-day calm winter stretch, that extra power-sector demand burns an additional **2.17 TWh** of gas on top of baseline heating withdrawals.
* During the **199 days** of the warmer refill season (`HDD <= 12`), gas-fired generation averaged **106.74 GWh/d**, leaving room for average net storage injections of **+464.51 GWh/d**.

| Weather Regime | Days | Avg Temp (°C) | Avg Wind (km/h) | Avg HDD | Avg Gas Power (GWh/d) | Avg Net Storage Flow (GWh/d) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Heating Load (Windy)** | 8 | 0.11 | 20.97 | 17.89 | 206.07 | -1,281.28 |
| **Peak Drawdown (Cold & Calm)** | 66 | 0.48 | 7.99 | 17.52 | 278.34 | -1,245.38 |
| **Refill Season** | 199 | 15.59 | 9.68 | 3.68 | 106.74 | +464.51 |

![Weather & Power Coupling Dashboard](dashboard_coupling_preview.png)

---

## Repository Contents

* `*.ipynb` — Jupyter notebook covering Open-Meteo API ingestion, `-6h` gas-day alignment, HDD feature engineering, SQLite queries, and data quality checks.
* `*.sqlite` / `*.db` — Local SQLite database storing the daily gas, weather, and power tables.
* `*.xlsx` — Multi-sheet Excel workbook with monthly balances and autumn refill scenario calculations.
* `star_schema/` — Normalized CSV exports (`fact_daily_market.csv`, `dim_calendar.csv`, `dim_demand_condition.csv`) used in Power BI.
* `German_Gas_Storage_Dashboard.pbix` — Interactive 2-page Power BI Desktop report.
