# How much will the car be worth when the loan ends?
**Collateral risk for Chilean auto lenders** · BUS 32120 Final Project · Group 11 (Santiago Tocornal, Fernando Nunez)

**Audience:** the credit-risk team of a Chilean auto-finance company. The car is the collateral for each loan, so the team needs to know what it will be worth at the end of a 48-month loan in order to set loan-to-value limits, down payments and provisions.

**Main findings**
- The median car keeps **73%** of its value after 4 years, but **when the loan is written matters more than which car**: loans written in 2003–05 kept ~57%, while loans written in 2020 kept ~93%.
- Car features (price, brand origin, body type) shift retention by a few points. Cheap cars and Korean/Japanese brands keep more; expensive cars, Chinese and European mass-market brands keep less.
- Linear regression: car features alone explain R² = 0.10; adding the **consumer-loan rate, the dollar and inflation at origination** raises it to **0.42** (RMSE 8.9 pp).
- Logistic regression flags weak collateral (keeps < 65%) with 83% accuracy; at a 0.3 cut-off it catches 65% of weak loans. The 65% line is our assumption; the conclusions hold for 55–75% (report section 9.3).
- **Out-of-time test:** trained on 2004–16, the model misses the 2021–24 used-car boom. Recommendation: use the models to rank cars, and handle the market level with scenarios.

## Files
| File | What it is |
|---|---|
| `01_Final_Group11_Car_Collateral.ipynb` | **Main report**: introduction, data download and cleaning, data-quality checks, SQLite database, feature engineering, EDA, two models, verification, conclusions |
| `02_SQL_Queries_Group11.ipynb` | **All SQL queries** (13), each with what / how / why and a summary of its result |
| `03_Appendix_Group11.ipynb` | Two modeling approaches we tried and dropped, and why |
| `Presentation_Group11.pdf` | In-class presentation deck, 13 slides plus an appendix slide on the 65% weak-collateral threshold (source: `presentation/deck.html`) |
| `requirements.txt` | Python packages |
| `credentials_template.py` | Format of the Banco Central API login file |

## Data
| Dataset | Source |
|---|---|
| *Tasación fiscal* of light vehicles 2000–2026 (1.25 M rows) | [SII](https://www.sii.cl/servicios_online/1049-2612.html), downloaded by the notebook |
| Exchange rate, inflation, WTI oil, consumer-loan rate > 3 years, new-car sales (ANAC) | [Banco Central de Chile API](https://si3.bcentral.cl/estadisticas/Principal1/Web_Services/index.htm) |
| Brand → origin group | built by us, in the notebook |

Raw files and the SQLite database are not in the repo (see `.gitignore`); the notebooks rebuild them.

## How to run
1. `pip install -r requirements.txt`
2. Create a free Banco Central API account, copy `credentials_template.py` to `credentials.py` and fill in your login.
3. Run `01_Final_Group11_Car_Collateral.ipynb` (downloads ~80 MB from the SII the first time, then ~1 minute). It creates `data/car_collateral.sqlite`.
4. Run `02_SQL_Queries_Group11.ipynb`, then `03_Appendix_Group11.ipynb` (the appendix uses the `loans` table created by SQL query 7).

## Rubric map
| Requirement | Where |
|---|---|
| ≥ 10 SQL queries, ≥ 3 joins, ≥ 2 window functions, ≥ 2 group by, ≥ 2 subqueries | `02_SQL…`, query map at the top (13 queries) |
| ≥ 4 charts with titles, labels and legends (no pandas plotting) | report sections 4, 8, 9 (9 charts, matplotlib/seaborn) |
| ≥ 3 aggregate tables, ≥ 3 pandas `groupby`, `apply`/`map` | report sections 4.3, 5, 7, 8 |
| Data quality: missing values, oddities, validity checks | report section 4, SQL queries 1–3 and 8 |
| Feature engineering: OHE, dummies, ratios, interactions, outliers, scaling | report sections 5 and 7, `StandardScaler` in section 9 |
| Two models with metrics (R², RMSE, accuracy, confusion matrix) | report section 9 |
| More than one dataset | SII + 5 Banco Central series + brand lookup |
