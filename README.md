# Case Study 2: A currency factor model for a Canadian investor

Financial Econometrics, Samuel Lewis.

## How to run

1. Install Python 3.12+ and the packages: `pip install pandas numpy scipy statsmodels matplotlib jupyter`
2. Open `case2.ipynb` and run all cells from top to bottom (Run All).

All data are in `data/` and are read by relative path. It writes the tables to `output/tables/`, the figures to `output/figures/` and the numbers quoted in the report to `output/numbers.json`.

## Data (`data/`)

| File | Content | Source |
|------|---------|--------|
| `wrds_h10_fx.csv` | Monthly exchange rates, Jan 2000 to Jan 2025: `excaus` (CAD per USD), `exuseu` (USD per EUR), `exjpus` (JPY per USD), `exmxus` (MXN per USD), `exalus` (AUD per USD, already inverted) | Federal Reserve H.10, via WRDS (Federal Reserve Bank Reports), downloaded Dec 2026 |
| `fred_factors.csv` | Monthly averages, Dec 1999 to Jan 2025: WTI oil (`MCOILWTICO`), VIX (`VIXCLS`), IMF all-commodity index (`PALLFNFINDEXM`), OECD share prices US (`SPASTT01USM661N`) and Canada (`SPASTT01CAM661N`), 3-month interbank rates CA/US/EA/AU/MX (`IR3TIB01xxM156N`), Japan call money rate (`IRSTCI01JPM156N`), US 3-month T-bill (`TB3MS`) | FRED, Federal Reserve Bank of St. Louis, downloaded Dec 3 2026 |

CAD cross rates are built in the notebook by triangulation through the USD.

## Structure of the notebook

- Question 1: CAD cross rates, factor data, log returns, descriptive statistics and graphs
- Question 2: principal component analysis written by hand (only `np.linalg.eigh` is built in),
  covariance matrix, eigenvalues/eigenvectors, PC values, scree table and graph, rolling PCA,
  correlation of the PCs with candidate factors
- Question 3: dollar (DOL) and carry (CARRY) factors, five factor models with Newey–West
  standard errors, subsample stability, multicollinearity, residual checks, out-of-sample R²
- Question 4: stress test with the macro factor model
