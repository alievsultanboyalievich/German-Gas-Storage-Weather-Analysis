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
