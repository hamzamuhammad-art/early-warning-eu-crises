# Data dictionary

`thesis_annual_dataset_FINAL.csv`: 660 rows (30 economies x 2003-2024), 90 columns. The notebook drops 2024, whose next-year label does not exist, leaving 630 modelling rows (2003-2023).

## Base indicators (17)

| Column | Meaning | Source |
|---|---|---|
| `Country_Code` | ISO3 country code | - |
| `Country_Name` | Country name | - |
| `year` | Calendar year | - |
| `gdp_growth` | Real GDP growth, % per year | World Bank WDI NY.GDP.MKTP.KD.ZG |
| `inflation` | Inflation, consumer prices, % per year | World Bank WDI FP.CPI.TOTL.ZG |
| `unemployment` | Unemployment, % of labour force | World Bank WDI SL.UEM.TOTL.ZS |
| `current_account` | Current account balance, % of GDP | World Bank WDI BN.CAB.XOKA.GD.ZS |
| `fdi_inflows` | Foreign direct investment, net inflows, % of GDP | World Bank WDI BX.KLT.DINV.WD.GD.ZS |
| `private_credit_gdp` | Private credit, % of GDP | World Bank WDI FS.AST.PRVT.GD.ZS |
| `gdp_per_capita_growth` | GDP per capita growth, % per year | World Bank WDI NY.GDP.PCAP.KD.ZG |
| `exports_gdp` | Exports of goods and services, % of GDP | World Bank WDI NE.EXP.GNFS.ZS |
| `imports_gdp` | Imports of goods and services, % of GDP | World Bank WDI NE.IMP.GNFS.ZS |
| `gov_expenditure` | Government expenditure, % of GDP | World Bank WDI GC.XPN.TOTL.GD.ZS |
| `gov_effectiveness` | Government effectiveness (estimate) | World Bank WGI GE.EST |
| `rule_of_law` | Rule of law (estimate) | World Bank WGI RL.EST |
| `control_corruption` | Control of corruption (estimate) | World Bank WGI CC.EST |
| `political_stability` | Political stability (estimate) | World Bank WGI PV.EST |
| `debt_gdp` | General government gross debt, % of GDP | IMF DataMapper GGXWDG_NGDP |
| `fiscal_balance` | General government net lending/borrowing, % of GDP | IMF DataMapper GGXCNL_NGDP |
| `vix` | Annual average of the Cboe VIX (same value for all countries in a year) | Cboe, entered by hand |

## Derived features (66 = 11 indicators x 6)

Created inside each country, using only the current and past years:

| Suffix | Meaning |
|---|---|
| `_lag1`, `_lag2`, `_lag3` | the value 1, 2 or 3 years earlier |
| `_diff1` | this year minus last year |
| `_roll3`, `_roll5` | average of the current year and the previous 2 or 4 years (shorter window at the start) |

The 11 indicators with these versions: `gdp_growth`, `inflation`, `unemployment`, `current_account`, `debt_gdp`, `fiscal_balance`, `private_credit_gdp`, `vix`, `gov_effectiveness`, `rule_of_law`, `control_corruption`.

17 base indicators + 66 derived = **83 features**.

## Crisis columns (hand-coded calendar)

| Column | Meaning |
|---|---|
| `crisis` | 1 if the country is in a crisis in that year, else 0 |
| `crisis_type` | financial, sovereign, pandemic, energy or recession (at most one type per country-year) |
| `crisis_lead1` | **the model label**: `crisis` of the next year |
| `crisis_lead2` | `crisis` two years ahead (not used for the main results) |

In the full table 155 of 660 country-years are crisis years: financial 53, sovereign 35, pandemic 30, energy 24, recession 13. For the 2024 rows `crisis_lead1` is a placeholder 0 (the next year is not observed), so they are excluded from modelling.

Missing values were filled by linear interpolation within each country, with the global median as the fallback. Not included in the 83 features: identifiers and the crisis columns.
