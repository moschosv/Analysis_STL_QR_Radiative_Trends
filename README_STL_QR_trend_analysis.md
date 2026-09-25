# STL–QR trend-analysis notebook

This README explains how to run `MHD_STL_QR_trend_analysis.ipynb`.

## 1. Purpose

The notebook performs the concentration-trend workflow for aerosol-component time series:

1. reads a timestamped concentration workbook;
2. reindexes the data to the selected hourly analysis period;
3. aggregates hourly data to monthly means;
4. replaces missing or incomplete months using the median of the same calendar month across sufficiently complete years;
5. applies STL decomposition or a fixed-calendar-month seasonal decomposition;
6. fits quantile regression to the extracted trend component;
7. exports trend tables, diagnostic tables and figures;
8. writes a mass-trend workbook for the Monte Carlo clear-sky direct aerosol–radiation notebook.

Gap filling is applied after component/source attribution and monthly aggregation. It is used only to construct the continuous monthly series required for the primary STL analysis.

## 2. Required software

Use Python 3.11 or a recent Python 3.x installation with these packages:

```bash
pip install numpy pandas scipy statsmodels matplotlib openpyxl jupyter
```

Alternatively:

```bash
conda create -n aerosol-analysis python=3.11 numpy pandas scipy statsmodels matplotlib openpyxl jupyter -c conda-forge
conda activate aerosol-analysis
```

## 3. Required input file

Prepare an Excel workbook, for example:

```text
data/concentration_timeseries.xlsx
```

The first column must contain timestamps. The remaining columns contain the component concentration time series. The default variable list is:

```text
AS_a
Peat-OA
Oil_Petrol-OA
OOA_a
BC
AN
BBOA
MSA
OOA_m
PMOA
AS_m
SS
```

For the source-attributed AS and OOA fractions, suffix `m` denotes the marine-sector/low-combustion fraction and suffix `a` denotes the complementary continental/pollution-influenced fraction. BBOA is retained as a separate mixed-origin combustion component.

The default sheet name is `Sheet1`. Change `INPUT_SHEET` in the configuration cell if needed.

## 4. Folder setup

```text
project_folder/
├── MHD_STL_QR_trend_analysis.ipynb
├── README_STL_QR_trend_analysis.md
└── data/
    └── concentration_timeseries.xlsx
```

The notebook creates its output folder automatically.

## 5. Configuration

The default paths are:

```python
INPUT_WORKBOOK = Path("data/concentration_timeseries.xlsx")
INPUT_SHEET = "Sheet1"
OUTPUT_DIR = Path("outputs_stl_qr")
```

The analysis period is:

```python
ANALYSIS_START = "2008-12-01 00:00:00"
ANALYSIS_END = "2019-05-31 23:00:00"
```

The monthly-completeness threshold is:

```python
MIN_MONTHLY_COMPLETENESS = 0.25
```

The exported median-quantile trend workbook used by the Monte Carlo notebook is controlled by:

```python
EXPORT_RADIATIVE_TAU = 0.50
```

## 6. Base-case run

The default decomposition settings are:

```python
DECOMPOSITION_NAME = "S1_base"
USE_PERIODIC_SEASONALITY = False
PERIOD = 12
STL_SEASONAL = 7
TREND_WINDOW = 23
ROBUST_STL = True
```

Run all cells. Outputs are written to:

```text
outputs_stl_qr/
```

## 7. Main output files

```text
outputs_stl_qr/qr_tau_grid.csv
outputs_stl_qr/q25_q50_q75.csv
outputs_stl_qr/decomposition_components.csv
outputs_stl_qr/monthly_completeness.csv
outputs_stl_qr/imputation_summary.csv
outputs_stl_qr/stl_qr_summary_tables.xlsx
outputs_stl_qr/mass_trends_tau0.50.xlsx
outputs_stl_qr/figures/
```

`mass_trends_tau0.50.xlsx` uses the revised species names (`OOA_m`, `AS_m`) and is formatted for direct use in the Monte Carlo notebook.

## 8. Alternative STL configurations

The notebook runs one decomposition configuration at a time. Change the configuration values and output directory, then rerun all cells.

### S1/base case

```python
DECOMPOSITION_NAME = "S1_base"
USE_PERIODIC_SEASONALITY = False
STL_SEASONAL = 7
TREND_WINDOW = 23
OUTPUT_DIR = Path("outputs_stl_qr_S1_base")
```

### S2

```python
DECOMPOSITION_NAME = "S2_seasonal13_trend21"
USE_PERIODIC_SEASONALITY = False
STL_SEASONAL = 13
TREND_WINDOW = 21
OUTPUT_DIR = Path("outputs_stl_qr_S2_seasonal13_trend21")
```

### S3/fixed calendar-month seasonality

```python
DECOMPOSITION_NAME = "S3_periodic_trend19"
USE_PERIODIC_SEASONALITY = True
TREND_WINDOW = 19
OUTPUT_DIR = Path("outputs_stl_qr_S3_periodic_trend19")
```

### S4

```python
DECOMPOSITION_NAME = "S4_seasonal13_trend49"
USE_PERIODIC_SEASONALITY = False
STL_SEASONAL = 13
TREND_WINDOW = 49
OUTPUT_DIR = Path("outputs_stl_qr_S4_seasonal13_trend49")
```

### S5/fixed calendar-month seasonality

```python
DECOMPOSITION_NAME = "S5_periodic_trend61"
USE_PERIODIC_SEASONALITY = True
TREND_WINDOW = 61
OUTPUT_DIR = Path("outputs_stl_qr_S5_periodic_trend61")
```

The `q25_q50_q75.csv` files from different output directories can be combined to compare sensitivity to decomposition settings.

## 9. Confidence intervals

Quantile-regression slope confidence intervals are the asymptotic 95% intervals returned by `statsmodels QuantReg` for the fitted slope coefficient.

## 10. Troubleshooting

- If the notebook reports missing columns, confirm that the Excel column names match `VARIABLES` exactly.
- If the input file or sheet cannot be found, check `INPUT_WORKBOOK` and `INPUT_SHEET`.
- If the data are already monthly, adapt the loading/aggregation step rather than reindexing them to an hourly grid.
