# German Underground Gas Storage, Weather & Power Generation Analysis (2026)

This project looks at how winter temperatures, wind speeds, and gas-fired electricity generation affected Germany's underground natural gas storage between January 1 and September 30, 2026 (273 European Gas Days).

I built this pipeline to work with multi-source energy data across Python, SQLite, Excel, and Power BI focusing on gas-day time alignment, statutory refill math, and the link between cold, low-wind weather and power-sector gas demand.

![Storage Security Dashboard](dashboard_preview.png)

---

## Data Sources

In European energy markets, gas and electricity are tightly linked especially in winter when low wind output forces gas-fired power plants to ramp up at the exact same time residential heating demand peaks. To analyze that relationship, I combined three public datasets:

* Gas Storage (GIE AGSI+): Daily German working gas inventory (TWh), fill level (%), and daily injection and withdrawal flows (GWh/d).
* Weather (Open-Meteo API): Hourly 2m temperature (°C) and 10m wind speed (km/h) pulled via REST API for central Germany (51.16° N, 10.45° E).
* Power Generation (Bundesnetzagentur / SMARD.de): Hourly gas-fired and renewable electricity generation across Germany.

---

## What I Built & Achieved

1. Gas-Day Alignment & Feature Engineering (`Python`, `Pandas`, `NumPy`):
   * European gas markets operate on a 06:00–06:00 CET Gas Day, whereas electricity data uses a 00:00–24:00 calendar day. Before aggregating hourly power and weather records to daily totals, I shifted timestamps by -6 hours so each gas day matched the exact 24-hour physical delivery window.
   * Converted hourly temperatures into daily Heating Degree Days (HDD = max(0, 18 - T_avg)) and classified each day into three operating regimes (Refill Season, Heating Load (Windy), and Peak Drawdown (Cold & Calm)).
   * Built automated validation checks before export to verify continuous daily coverage (273 days), zero missing values, and physical bounds on storage fill percentages.

2. Relational SQL Modeling & Refill Scenarios (`SQLite`):
   * Stored the cleaned gas, weather, and power tables in a local SQLite database and joined them on gas_day.
   * Used CTEs (WITH) and window functions (LAG(), 7-day rolling averages) to measure daily drawdown swings and model how fast Germany needed to inject gas after September 30 to meet statutory winter storage targets under the German Energy Industry Act (*EnWG*).

3. Reporting & Star Schema BI (`Excel` & `Power BI`):
   * Exported a 4-sheet Excel summary workbook (openpyxl) covering monthly balances, weather regimes, and autumn refill scenarios.
   * Built a 2-page Power BI report backed by a 3-table Star Schema (fact_daily_market, dim_calendar, dim_demand_condition) with custom DAX measures (LASTNONBLANKVALUE, CALCULATE, DIVIDE) so storage fill levels, refill deficits, and weather regime averages update dynamically with slicers.

---

## Key Findings

### 1. Winter Storage Drawdown & Autumn Refill Deficit
Heavy winter withdrawals drained 91.13 TWh from German storage across January (-61.50 TWh) and February (-29.63 TWh), pushing fill levels down to a winter low of 20.46% in February (with peak single-day withdrawals reaching 3,106.4 GWh/d).

From March through September, seven months of net injections (+91.12 TWh) restored inventory to 58.03% (143.63 TWh) by September 30. That still left a 54.39 TWh deficit below Germany's 80% EnWG November 1 statutory target (198.02 TWh) requiring October injections to run at 3.6x the average summer pace to close the gap on time.

| Pre-Winter Storage Target | Target Inventory (TWh) | Deficit from Sep 30 (TWh) | Required Pace (GWh/d) | Multiple vs. Summer Pace | Est. LNG Cargoes (~1 TWh) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 80% EnWG Target by Nov 1 (31 days) | 198.02 | 54.39 | 1,754.4 | 3.6x | ~54 |
| 85% Buffer by Nov 1 (31 days) | 210.40 | 66.76 | 2,153.7 | 4.4x | ~67 |
| 90% Buffer by Dec 1 (61 days) | 222.77 | 79.14 | 1,297.4 | 2.6x | ~79 |

## What Germany Can Do Now (As of November 29, 2026) (# My Proposed Solutions)

Because Germany entered the heating season behind schedule, ending September at **58.03% (143.63 TWh)**, **54.39 TWh** short of the 80% EnWG benchmark, underground reserves are entering December unusually tight. You cannot go back in time to refill caverns in summer, so solving the problem today requires two tracks: **managing physical withdrawal risk through March 2027**, and **fixing the commercial spread problem before the 2027 refill cycle starts**.

### 1. Potential Immediate Winter Measures (December 2026 – March 2027)

* **Treat Underground Storage as a Peak Insurance Buffer, Not Baseload Supply:**
  In my dataset, peak winter withdrawals reached **3,106.4 GWh/d**. Physically, underground pore storages lose withdrawal pressure once fill levels drop below roughly 25–30%, meaning the bottom quarter of stored gas cannot be extracted fast enough during a severe cold snap. Instead of drawing down storage steadily every week, **Trading Hub Europe (THE)** and major shippers should run a strict two-speed dispatch approach: maximize continuous Norwegian pipeline imports and coastal FSRU regasification (**Wilhelmshaven, Brunsbüttel, Stade, Mukran**) to cover baseline heating on mild winter days, and use **opportunistic weekend or windy-night micro-injections** whenever spot prices dip during warm Atlantic storms. Stored gas should be preserved for deep frost (`HDD > 15`) and multi-day wind lulls.

* **Launch Weather-Triggered "Dunkelflaute Strike Tenders" for Heavy Industry:**
  My analysis showed that across **66 cold and calm days** (`HDD > 12`, wind `< 15 km/h`), gas-fired power generation jumped by **+35%** (from **206.07** to **278.34 GWh/d**), burning an extra **2.17 TWh** of gas per 30 calm days. When storage is already tight in December, burning scarce gas molecules to generate electricity during a wind lull directly threatens late-winter heating reserves. Rather than waiting for emergency rationing, THE and the transmission grid operators can run **48-hour automated curtailment tenders** triggered whenever day-ahead weather forecasts show wind below `15 km/h` and temperatures below `3°C`. Paying chemical, paper, and steel plants to shift energy-intensive batch runs by 48–72 hours during calm frost windows is typically cheaper than buying spiked winter spot gas and leaves physical TWh in the ground for households that cannot switch fuels.

* **Temporary Merit-Order Fuel Switching & Winter Import Priority:**
  During multi-day winter wind droughts when gas reserves are below historical norms, power-sector dispatch should temporarily prioritize available coal/lignite reserve capacity and maximize cross-border electricity imports from French nuclear and Nordic hydro interconnectors. Even with EU ETS carbon costs, burning coal for a 5-day *Dunkelflaute* in January is far less risky than depleting underground gas caverns before February frost arrives.

### 2. Fixing the Root Cause Before Spring 2027

* **Replace Rigid Calendar Fill Mandates with Market-Neutral Spread Contracts (CfDs):**
  Germany missed its 2026 refill target largely because flat or inverted summer–winter gas forward spreads removed the financial incentive for private traders to inject gas in summer while rigid statutory deadlines signaled to global LNG sellers exactly when German buyers were forced to buy. Before the 2027 injection season opens in April, regulators should replace hard calendar quotas with **Storage Spread Contracts-for-Difference (CfDs)**. If the summer–winter price spread narrows below injection and financing costs, THE covers the gap; if the spread widens, traders pay back the excess. That restores private commercial arbitrage without creating predictable autumn buying spikes.

* **Scale Hybrid Heat Pumps & Automated Smart-Meter Tariffs:**
  On the structural demand side, subsidizing **hybrid heat pumps** (which run on renewable electricity during mild weather and switch to existing gas boilers only during extreme frost above `HDD 15`) cuts baseline winter gas consumption without overloading local distribution grids on the coldest days of the year.

### 2. Cold Weather & Low-Wind Power-Sector Coupling
Across all cold days (HDD > 12), residential and industrial heating drove heavy net storage withdrawals averaging 1,245–1,281 GWh/d. However, power-sector gas burn depended heavily on wind speeds:

* On cold days when wind speeds fell below 15 km/h (66 days), gas-fired electricity generation jumped from 206.07 GWh/d (on windy cold days) to 278.34 GWh/d a +35% increase (+72.27 GWh/d).
* Sustained over a 30-day calm winter stretch, that extra power-sector demand burns an additional 2.17 TWh of gas on top of baseline heating withdrawals.
* During the 199 days of the warmer refill season (HDD <= 12), gas-fired generation averaged 106.74 GWh/d, leaving room for average net storage injections of +464.51 GWh/d.

| Weather Regime | Days | Avg Temp (°C) | Avg Wind (km/h) | Avg HDD | Avg Gas Power (GWh/d) | Avg Net Storage Flow (GWh/d) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Heating Load (Windy) | 8 | 0.11 | 20.97 | 17.89 | 206.07 | -1,281.28 |
| Peak Drawdown (Cold & Calm) | 66 | 0.48 | 7.99 | 17.52 | 278.34 | -1,245.38 |
| Refill Season | 199 | 15.59 | 9.68 | 3.68 | 106.74 | +464.51 |

![Weather & Power Coupling Dashboard](dashboard_coupling_preview.png)

---

## Repository Contents

* *.ipynb Jupyter notebook covering Open-Meteo API ingestion, -6h gas-day alignment, HDD feature engineering, SQLite queries, and data quality checks.
* *.sqlite / *.db Local SQLite database storing the daily gas, weather, and power tables.
* *.xlsx Multi-sheet Excel workbook with monthly balances and autumn refill scenario calculations.
* star_schema/ Normalized CSV exports (fact_daily_market.csv, dim_calendar.csv, dim_demand_condition.csv) used in Power BI.
* German_Gas_Storage_Dashboard.pbix Interactive 2-page Power BI Desktop report.
