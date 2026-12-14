# Quantifying Transboundary Aerosol Drift and Biomass-Burning Emissions on Regional Air Quality Across the Himalayan Foothills and Northeast India (FY 2023–2025)

## 1. Project Overview

This repository houses a multi-workbook empirical and statistical investigation examining fine particulate matter ($\text{PM}_{2.5}$) and Central Pollution Control Board National Air Quality Index (`CPCB_AQI`) dynamics across ecologically sensitive mountain and valley airsheds in India from **January 1, 2023, to December 31, 2025 (FY 2023–2025)**[cite: 1, 5].

> **Note on Uploaded Files:** Although the prompt refers to "three Excel datasets," the workspace actually contains **nine Excel workbooks** organized across two analytical modules (`module 1 part 1 .xlsx` through `module 1 part 5.xlsx`, and `module 2 part 1.xlsx` through `module 2 part 4.xlsx`), accompanied by the compiled research report (`Final Fixed Report for Statistics Presentation.pdf`)[cite: 1]. All nine Excel workbooks are fully documented below without omission or fabrication.

### Geographical Focus
* **Northeast India (Module 2 — Primary Regional Focus):** Three state capitals situated across distinct topographic basins—**Guwahati, Assam** (Brahmaputra Valley corridor), **Imphal, Manipur** (enclosed intermontane Imphal Valley bowl), and **Aizawl, Mizoram** (steep jhum-cultivated ridge-valley terrain)[cite: 5, 14].
* **Western Himalayan Foothills (Module 1 — Comparative Foothill Focus):** Two closely situated Uttarakhand urban centers along the northern margin of the Indo-Gangetic Plain (IGP)—**Dehradun** (broad Doon Valley intermontane basin) and **Rishikesh** (narrow Ganges River gorge at the plain-to-mountain threshold)[cite: 5, 11].

### Importance of Studying Air Quality in These Regions
While regulatory monitoring in South Asia has historically concentrated on flat alluvial megacities in the central IGP, forested intermontane valleys in Northeast India and foothill gorges along the Himalayas experience acute, seasonally inverting particulate episodes[cite: 1, 3, 4]. Quantifying how external transboundary plumes (post-monsoon IGP drift) and seasonal pre-monsoon forest fires / slash-and-burn (*jhum*) agriculture elevate urban `CPCB_AQI` and $\text{PM}_{2.5}$ provides critical empirical evidence for basin-specific airshed management and public health protection[cite: 4, 8, 9].

---

## 2. Project Objectives

Based on the statistical workflows, formulas, and models built inside the nine Excel workbooks, this project investigates the following objectives:

1. **Quantify Seasonal Air Quality Shifts (Module 1 & Module 2):** Measure exact changes between wet Southwest Monsoon baselines (July–September in Module 1; June–September in Module 2) and peak pollution windows (October–November post-monsoon drift in Uttarakhand; February–May pre-monsoon burning in Northeast India)[cite: 12, 17].
2. **Evaluate Topographic Trapping vs. Baseline Persistence (Module 1):** Test via Pearson correlation ($r$), coefficient of determination ($R^2$), Ordinary Least Squares (OLS) linear regression, and non-parametric box-plot summaries whether post-monsoon $\text{PM}_{2.5}$ drift scales linearly with monsoon baselines in Rishikesh versus Dehradun[cite: 13].
3. **Standardize Daily `CPCB_AQI` from Multi-Pollutant Telemetry (Module 2):** Compute individual pollutant sub-indices (`I_PM25`, `I_PM10`, `I_NO2`, `I_CO`) and assign governing daily `CPCB_AQI` values across a 1,096-day timeline (2023–2025) alongside NASA FIRMS MODIS active fire counts (`Fire_Count`) and Fire Radiative Power (`Total_FRP_MW`)[cite: 14, 15, 16, 17].
4. **Determine Atmospheric Smoke Transport Lags (Module 2):** Measure multi-day lagged cross-correlations (`Lag 0` to `Lag +3` days) between regional fire activity and urban particulate/AQI levels to quantify valley subsidence and plume residence times[cite: 17, 18].
5. **Test Statistical Significance & Dose-Response Relationships (Module 2):** Apply Welch's two-sample $t$-tests (assuming unequal variances) comparing Normal Days, All Fire Days, and High Fire Days ($\ge 10$ hotspots), and estimate bivariate OLS dose-response regressions of `CPCB_AQI` against `Total_FRP_MW` and 1-day lagged `Lag1_FRP_MW` during the February–May fire window[cite: 18, 19].

---

## 3. Dataset Description

### Module 1 Workbooks: Himalayan Foothills $\text{PM}_{2.5}$ Drift (FY 2023–2025)

| File Name | Worksheet Name(s) | Dimensions & Structure | Variables / Columns & Contents |
| :--- | :--- | :--- | :--- |
| `module 1 part 1 .xlsx` | `Sheet1` | 41 rows × 16 cols; 3 summary tables & 3 embedded charts | `Year` (`FY 2023`–`FY 2025`), `Location` (`Dehradun`, `Rishikesh`), `Monsoon Baseline Avg (Jul-Sep)`, `Post-Monsoon Drift Avg (Oct-Nov)`, `Net Drift Delta`, `Percentage Increase (%)`, plus Year-on-Year % change tables and qualitative research notes/limitations. |
| `module 1 part 2 .xlsx` | `Raw_Data`<br>`Descriptive_Stats`<br>`AQI Data&Observations`<br>`Error Bar Data& Std Devs` | 4 worksheets; aggregated annual seasonal metrics & 4 bar charts | Seasonal $\text{PM}_{2.5}$ averages (`Dehradun Monsoon`, `Dehradun Post Monsoon`, `Rishikesh Monsoon`, `Rishikesh Post Monsoon`), full Excel Descriptive Statistics tables (Mean, SE, Median, SD, Sample Variance, Skewness, Range, Min, Max, Sum, Count, 95% Confidence Level), confidence limits, and structured observation notes. |
| `module 1 part 3.xlsx` | `Cleaned Data`<br>`Module1_Boxplot` | `Cleaned Data`: 368 rows × 13 cols<br>`Module1_Boxplot`: 919 rows × 15 cols | Daily 24-hour $\text{PM}_{2.5}$ ($\mu\text{g/m}^3$) time series (`2023-01-01` to `2025-12-31`, with `'NA'` preserved for missing sensor days) for Dehradun and Rishikesh, plus stacked seasonal observations (`City Season`, `PM_2.5`) and a five-number box-plot summary table (`Valid N`, `Min`, `Q1 (25th)`, `Median (Q2)`, `Mean (x)`, `Q3 (75th)`, `Max`, `IQR`). |
| `module 1 part 4.xlsx` | `correlation analysis ` | 21 rows × 5 cols; 1 clustered bar chart | Annual seasonal $\text{PM}_{2.5}$ averages and separate correlation summary blocks for Dehradun and Rishikesh (`Sample Size (n)`, `Correlation (r)`, `R-Squared (R²)`, `P-Value (Significance)`, `Conclusion`). |
| `module 1 part 5.xlsx` | `Cleaned Dataset (FULL)`<br>`Regression Model 1 & 2`<br>`Visualisations and Key Notes` | `Cleaned Dataset (FULL)`: 368 rows × 13 cols<br>`Regression Model 1 & 2`: 65 rows × 10 cols; 6 charts<br>`Visualisations and Key Notes`: 38 rows × 1 col; 2 charts | Full 2023–2025 daily $\text{PM}_{2.5}$ archive alongside complete Excel Data Analysis ToolPak OLS Regression outputs (`SUMMARY OUTPUT`, `ANOVA`, `Coefficients`, `RESIDUAL OUTPUT`, `PROBABILITY OUTPUT`) modeling Post-Monsoon Drift ($Y$) on Monsoon Baseline ($X$) for Dehradun (Model 1) and Rishikesh (Model 2). |

---

### Module 2 Workbooks: Northeast India Biomass Burning & `CPCB_AQI` (2023–2025)

| File Name | Worksheet Name(s) | Dimensions & Structure | Variables / Columns & Contents |
| :--- | :--- | :--- | :--- |
| `module 2 part 1.xlsx` | `Module2_Part1_Descriptive_CI_Ch`<br>`Assam_Guwahati`<br>`Manipur_Imphal`<br>`Mizoram_Aizawl`<br>`Visualizations` | 1,096 daily records (`2023-01-01` to `2025-12-31`) per state sheet; 4 charts in `Visualizations` | **Core Telemetry:** `Timestamp`, `PM2.5 (µg/m³)`, `PM10 (µg/m³)`, `NO2 (µg/m³)`, `SO2 (µg/m³)`, `CO (mg/m³)`, `Fire_Count`, `Total_FRP_MW`.<br>**Computed Sub-Indices:** `I_PM25`, `I_PM10`, `I_NO2`, `I_CO`, `CPCB_AQI`.<br>**Embedded Analytics:** Full-year and Peak Season (`Feb–May`) Descriptive Statistics + 95% CIs, plus annual `AVERAGEIFS` tables (`Monsoon_Avg_AQI`, `PreMonsoon_Avg_AQI`, `AQI_Delta`, `PreMonsoon_Avg_FRP`). *(Note: `Module2_Part1_Descriptive_CI_Ch` is an empty placeholder sheet.)* |
| `module 2 part 2.xlsx` | `1_Master_Daily_Data`<br>`2_Lag_Correlation`<br>`3_Dual_Axis_Timeline`<br>`4_Fire_Boxplot` | `1_Master_Daily_Data`: 1,096 daily rows × 5 cols<br>3 charts across sheets | **Master Synchronized Table:** `Date`, `Region_Fire_Count` (combined regional fire count), `Guwahati_PM2.5`, `Imphal_PM2.5`, `Aizawl_PM2.5`.<br>**Lag Analysis (`2_Lag_Correlation`):** `CORREL` and two-tailed `TDIST` $p$-values across `Lag 0` to `Lag +3 Days` with written findings.<br>**Box-Plot Summary (`4_Fire_Boxplot`):** Background vs. Active Fire $\text{PM}_{2.5}$ five-number summaries (`Valid N`, `Min`, `Q1`, `Median`, `Mean`, `Q3`, `Max`, `IQR`). |
| `module 2 part 3.xlsx` | `Assam-Guwahati`<br>`Manipur-Imphal`<br>`Mizoram-Aizawl`<br>`Hypothesis Summary` | 1,096 daily rows per state sheet + 1 summary sheet; 1 chart | Daily pollutants, fire metrics, `Day_Category` (`Normal Day`, `Moderate Fire Day`, `High Fire Day` where `Fire_Count >= 10`), partitioned AQI columns (`All_Fire_Days_AQI`, `Normal_Days_AQI`, `High_Fire_Days_AQI`), Excel `t-Test: Two-Sample Assuming Unequal Variances` tables per state, and a consolidated `Hypothesis Summary` sheet. |
| `module 2 part 4.xlsx` | `Assam_Guwahati`<br>`Manipur_Imphal`<br>`Mizoram_Aizawl`<br>`Regression_Charts` | 1,096 daily rows + Feb–May filtered subset (`n = 359` Assam, `292` Manipur, `216` Mizoram); 3 charts | Adds `Lag1_FRP_MW` (1-day lagged Fire Radiative Power), filtered February–May burning-window tables, 4×4 correlation matrices (`Fire_Count`, `Total_FRP_MW`, `Lag1_FRP_MW`, `CPCB_AQI`), and two Excel ToolPak OLS regression outputs per state (`CPCB_AQI` vs. `Total_FRP_MW` and `CPCB_AQI` vs. `Lag1_FRP_MW`). |

> **Data Availability Note:** While `Fire_Count` and `Total_FRP_MW` cover the full 1,096-day timeline (including leap year 2024), ground monitoring records contain authentic sensor gaps (`'NA'` / blank cells)—most notably in Mizoram (Aizawl), which has 409 valid daily `CPCB_AQI` observations overall (`0` valid AQI records in FY 2025 due to sensor downtime) and 397 valid $\text{PM}_{2.5}$ records in `module 2 part 2.xlsx`, and Manipur (Imphal), which has 685 valid daily `CPCB_AQI` records[cite: 14, 16, 27]. No artificial zero-imputation was applied[cite: 11].

---

## 4. Statistical Analysis

Every statistical method documented below is directly implemented via Excel formulas (`AVERAGEIFS`, `CORREL`, `TDIST`, `TINV`, `VAR`, `COUNT`, `MAX`, `ROUND`, `CONFIDENCE.T`) or the Excel Data Analysis ToolPak inside the uploaded workbooks:

### 4.1 Seasonal Regime Partitioning & Net Deltas
* **Module 1 (`module 1 part 1 .xlsx`, `part 2 .xlsx`):** Partitions daily $\text{PM}_{2.5}$ into **Monsoon Baseline (Jul–Sep)** and **Post-Monsoon Drift (Oct–Nov)** for FY 2023, FY 2024, and FY 2025, computing $\text{Net Drift Delta} = \bar{X}_{\text{Post-Monsoon}} - \bar{X}_{\text{Monsoon}}$ and relative percentage increases.
* **Module 2 (`module 2 part 1.xlsx`):** Uses dynamic `AVERAGEIFS` formulas across date boundaries to compare **Monsoon Baseline (Jun–Sep)** against **Pre-Monsoon Fire Season (Feb–May)** for `CPCB_AQI` and daily `Total_FRP_MW`.

### 4.2 Descriptive Statistics & 95% Confidence Intervals
* Computed in `module 1 part 2 .xlsx` (`Descriptive_Stats`) and `module 2 part 1.xlsx` (within each state sheet) using Excel's Descriptive Statistics tool: **Mean, Standard Error, Median, Mode, Standard Deviation, Sample Variance, Kurtosis, Skewness, Range, Minimum, Maximum, Sum, Count, and 95.0% Confidence Level** ($\bar{x} \pm \text{Margin of Error}$).

### 4.3 Non-Parametric Five-Number Summaries & Box-Plot Metrics
* **Module 1 (`module 1 part 3.xlsx` → `Module1_Boxplot`):** Evaluates daily $\text{PM}_{2.5}$ distributions across four city-season regimes (`Dehradun Monsoon`, `Dehradun Post-Monsoon`, `Rishikesh Monsoon`, `Rishikesh Post-Monsoon`) using `Valid N`, `Min`, `Q1 (25th)`, `Median (Q2)`, `Mean (x)`, `Q3 (75th)`, `Max`, and `IQR = Q3 - Q1`.
* **Module 2 (`module 2 part 2.xlsx` → `4_Fire_Boxplot`):** Contrasts daily $\text{PM}_{2.5}$ distributions between **Background Days** and **Active Fire Days** across Guwahati, Imphal, and Aizawl using the exact same five-number summary and `IQR` structure.

### 4.4 Bivariate Correlation & OLS Linear Regression (Module 1)
* **`module 1 part 4.xlsx` & `module 1 part 5.xlsx` (`Regression Model 1 & 2`):** Estimates simple OLS linear regression ($Y = \beta_0 + \beta_1 X$) predicting Post-Monsoon Drift $\text{PM}_{2.5}$ ($Y$) from Monsoon Baseline $\text{PM}_{2.5}$ ($X$) across $n = 3$ annual observations, generating full ANOVA tables ($F$-statistic, `Significance F`), slope coefficients, standard errors, $t$-statistics, $p$-values, residuals, and normal probability percentiles. *(Note: `part 4` and `part 5` use slightly different rounding/aggregation precision for Rishikesh's seasonal averages—e.g., `51.73` vs. `53.08` in 2023—yielding $R^2 = 0.9878, p = 0.0704$ in `part 4` and $R^2 = 0.9998, p = 0.0090$ in `part 5`.)*

### 4.5 Multi-Day Lagged Cross-Correlation Analysis (Module 2)
* **`module 2 part 2.xlsx` (`2_Lag_Correlation`):** Applies `=CORREL(...)` between `Region_Fire_Count` at day $t$ and urban daily $\text{PM}_{2.5}$ at $t+0, t+1, t+2,$ and $t+3$ days (`Lag 0` through `Lag +3 Days`), paired with exact two-tailed Student's $t$-distribution $p$-values via `=TDIST(ABS(r)*SQRT((n-2)/(1-r^2)), n-2, 2)`.

### 4.6 Two-Sample Welch's $t$-Tests Assuming Unequal Variances (Module 2)
* **`module 2 part 3.xlsx` (`Assam-Guwahati`, `Manipur-Imphal`, `Mizoram-Aizawl`, `Hypothesis Summary`):** Executes six Excel Data Analysis `t-Test: Two-Sample Assuming Unequal Variances` procedures ($\alpha = 0.05$, hypothesized mean difference $= 0$) testing:
  1. **All Fire Days vs. Normal Days** (`CPCB_AQI`)
  2. **High Fire Days ($\text{Fire\_Count} \ge 10$) vs. Normal Days** (`CPCB_AQI`)

### 4.7 Fire Radiative Power Dose-Response OLS Regressions (Module 2)
* **`module 2 part 4.xlsx`:** Filters observations to the active burning window (**February–May, 2023–2025**) and estimates two simple OLS regressions per state (`CPCB_AQI` regressed on same-day `Total_FRP_MW`, and `CPCB_AQI` regressed on 1-day lagged `Lag1_FRP_MW`) alongside 4×4 correlation matrices.

---

## 5. Data Visualization

Across the nine workbooks, **22 embedded Excel charts** were created to illustrate seasonal shifts, variance/error bounds, lagged correlations, synchronized timelines, and regression fits:

| Workbook & Sheet | Chart Type | Chart Title | What It Represents & Key Visual Pattern |
| :--- | :--- | :--- | :--- |
| `module 1 part 1 .xlsx` (`Sheet1`) | Clustered Bar Chart | *Comparison of AQI: Dehradun vs Rishikesh* | Contrasts Monsoon vs. Post-Monsoon mean $\text{PM}_{2.5}$ across both cities; visually highlights Rishikesh's 4× post-monsoon surge (`211.83` vs. `53.55`). |
| `module 1 part 1 .xlsx` (`Sheet1`) | Line Chart | *Year-wise AQI Trends: Dehradun and Rishikeshe* | Tracks annual trajectories across FY 2023–2025, showing a 2024 peak followed by a 2025 decline across both cities. |
| `module 1 part 1 .xlsx` (`Sheet1`) | Clustered Bar Chart | *Year-on-Year Percentage Change in AQI* | Displays YoY % growth in FY 2024 (positive post-monsoon spikes of `+35.2%` in Dehradun and `+12.1%` in Rishikesh) followed by negative YoY % drops in FY 2025. |
| `module 1 part 2 .xlsx` (`AQI Data&Observations`) | 2 Clustered Bar Charts | *Seasonal Mean PM2.5 Concentration* & *Year-wise Seasonal PM2.5 Comparison* | Compares overall 3-year seasonal means and year-by-year breakdowns across the four city-season categories. |
| `module 1 part 2 .xlsx` (`Error Bar Data& Std Devs`) | 2 Bar Charts (with Error Bars) | *Mean Air Quality Index (AQI)...* & *Standard Deviation of AQI...* | Visualizes 95% confidence error bars and standard deviations, illustrating low monsoon volatility (`SD = 2.74`–`5.24`) versus wide post-monsoon instability (`SD = 12.31`–`19.09`). |
| `module 1 part 4.xlsx` (`correlation analysis `) | Clustered Bar Chart | *Monsoon vs. Post-Monsoon Drift (2023–2025)* | Pairs Monsoon Baseline, Post-Monsoon Drift, and Net Drift Delta bars across all six city-year combinations. |
| `module 1 part 5.xlsx` (`Regression Model 1 & 2` & `Visualisations...`) | 8 Scatter Plots (Line Fit, Residual, Normal Probability) | *Dehradun / Rishikesh Line Fit Plot*, *Residual Plot*, & *Normal Probability Plot* | Shows a steep upward linear fit for Rishikesh ($R^2 = 0.9998$) versus a flat horizontal regression line for Dehradun ($R^2 = 0.0001$). |
| `module 2 part 1.xlsx` (`Visualizations`) | 1 Clustered Bar Chart + 3 Time-Series Bar Charts | *Regional Seasonal AQI Comparison (2023–2025)* & *Daily CPCB AQI vs. Total Fire Radiative Power* (Assam, Manipur, Mizoram) | Compares Monsoon vs. Pre-Monsoon mean `CPCB_AQI` across all three states and plots daily `Total_FRP_MW` spikes across the 2023–2025 timeline. |
| `module 2 part 2.xlsx` (`2_Lag_Correlation`) | Multi-Series Line Chart | *Lagged Cross-Correlation: Regional FF vs. Urban Air Quality* | Plots Pearson $r$ across `Lag 0`, `Lag +1`, `Lag +2`, and `Lag +3 Days`, illustrating sustained positive correlation for Imphal (`0.324`–`0.342`) and Guwahati (`0.260`–`0.264`) versus near-zero correlation for Aizawl. |
| `module 2 part 2.xlsx` (`3_Dual_Axis_Timeline`) | 2 Synchronized Bar/Timeline Charts | *Synchronized Daily FF Activity vs Imphal Daily PM2.5* & *...vs Guwahati Daily PM2.5* | Aligns daily `Region_Fire_Count` against daily urban $\text{PM}_{2.5}$ across 1,096 consecutive days (`2023-01-01` to `2025-12-31`), showing recurring March–April co-peaking. |
| `module 2 part 3.xlsx` (`Hypothesis Summary`) | Grouped Bar Chart | *Stepwise Escalation of Mean CPCB AQI Across Fire Activity Regimes (FY 2023–2025)* | Displays stepwise mean `CPCB_AQI` escalation from Normal Days $\rightarrow$ All Fire Days $\rightarrow$ High Fire Days ($\ge 10$) for Guwahati and Imphal, contrasted with Aizawl. |
| `module 2 part 4.xlsx` (`Regression_Charts`) | 3 Scatter Charts | *Assam / Manipur / Mizoram: CPCB AQI vs. Fire Radiative Power Dose-Response (Feb–May, 2023–2025)* | Visualizes positive linear dose-response relationships between `Total_FRP_MW` and `CPCB_AQI` during the active spring burning season. |

---

## 6. Key Findings and Insights

### 6.1 Module 1 Findings: Himalayan Foothills (Dehradun vs. Rishikesh)

#### Annual & 3-Year Seasonal $\text{PM}_{2.5}$ Comparison (`module 1 part 1 .xlsx` & `part 2 .xlsx`)
| Location | Financial Year | Monsoon Baseline Avg (Jul–Sep) ($\mu\text{g/m}^3$) | Post-Monsoon Drift Avg (Oct–Nov) ($\mu\text{g/m}^3$) | Net Drift Delta ($\Delta$) ($\mu\text{g/m}^3$) | Relative Surge (%) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Dehradun** | FY 2023 | 20.44 | 46.66 | +26.22 | +128.3% |
| **Dehradun** | FY 2024 | 16.39 | 63.09 | +46.70 | +284.9% |
| **Dehradun** | FY 2025 | 15.21 | 38.99 | +23.78 | +156.4% |
| **Dehradun (3-Yr Mean)** | **FY 2023–2025** | **17.35** ($\text{SD} = 2.74$) | **49.58** ($\text{SD} = 12.31$) | **+32.23** | **+185.8%** |
| **Rishikesh** | FY 2023 | 51.73 | 207.57 | +155.84 | +301.2% |
| **Rishikesh** | FY 2024 | 59.46 | 232.69 | +173.23 | +291.3% |
| **Rishikesh** | FY 2025 | 49.46 | 195.24 | +145.78 | +294.7% |
| **Rishikesh (3-Yr Mean)** | **FY 2023–2025** | **53.55** ($\text{SD} = 5.24$) | **211.83** ($\text{SD} = 19.09$) | **+158.28** | **+295.6%** |

* **Topographic Gorge Amplification:** Rishikesh's 3-year post-monsoon mean $\text{PM}_{2.5}$ (`211.83 µg/m³`) is **4.27× higher** than Dehradun's post-monsoon mean (`49.58 µg/m³`) and **12.21× higher** than Dehradun's monsoon baseline (`17.35 µg/m³`), with Net Drift Deltas (`+145.78` to `+173.23 µg/m³`) exceeding Dehradun's (`+23.78` to `+46.70 µg/m³`) by **3.71× to 6.13×**[cite: 21].
* **Distributional Displacement (`module 1 part 3.xlsx`):** In Rishikesh, the entire interquartile box shifts upward from Monsoon (`Median = 48.61`, `Q1 = 37.37`, `Q3 = 60.48`, `IQR = 23.11 µg/m³`) to Post-Monsoon (`Median = 207.38`, `Q1 = 130.27`, `Q3 = 276.31`, `IQR = 146.05 µg/m³`, `Max = 672.58 µg/m³`), whereas Dehradun's post-monsoon `IQR` remains compact at `27.00 µg/m³` (`Median = 44.17 µg/m³`).
* **Contrasting OLS Regression Coupling (`module 1 part 5.xlsx`):** Rishikesh exhibits a steep positive slope ($\beta_1 = 3.49$, $R^2 = 0.9998$, $p = 0.0090$; or $R^2 = 0.9878, p = 0.0704$ in `part 4`), whereas Dehradun exhibits complete baseline decoupling ($\beta_1 = 0.047$, $R^2 = 0.0001$, $p = 0.9933$), demonstrating that external IGP haze spills into Doon Valley independently of local wet-season buildup.

---

### 6.2 Module 2 Findings: Northeast India Biomass Burning & `CPCB_AQI`

#### 1. Seasonal `CPCB_AQI` Regime Shifts (`module 2 part 1.xlsx` → `Visualizations`)
| State (Station) | Monsoon Average AQI (Jun–Sep) | Pre-Monsoon Average AQI (Feb–May) | Net Seasonal Surge ($\Delta$) | Proportional Surge (%) | Peak Single-Day Fire Intensity (`Total_FRP_MW`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Assam (Guwahati)** | 132.88 | 161.42 | +28.53 | +21.5% | 36,059.8 MW (485 fires) |
| **Manipur (Imphal)** | 24.14 | 47.34 | +23.21 | +96.1% | 65,876.0 MW (304 max fires) |
| **Mizoram (Aizawl)** | 50.37 | 108.81 | +58.44 | +116.0% | 67,914.6 MW (579 max fires) |

* **Urban Floor vs. Proportional Shock:** Guwahati operates on an elevated urban-industrial baseline (`132.88` Monsoon AQI) and surges to `161.42` in Feb–May (with strong positive jumps of `+61.45` in 2024 and `+68.66` in 2025 once anomalous 2023 summer dust is accounted for)[cite: 27, 28, 34]. Conversely, Imphal (`+96.1%`) and Aizawl (`+116.0%`) start from clean monsoon baselines and nearly or more than double during the spring burning window[cite: 28, 34].

#### 2. Multi-Day Lagged Cross-Correlation (`module 2 part 2.xlsx` → `2_Lag_Correlation`)
| Lag Window | Guwahati $r$ ($p$-value) | Imphal $r$ ($p$-value) | Aizawl $r$ ($p$-value) |
| :--- | :---: | :---: | :---: |
| **Lag 0 (Same Day)** | $0.2631$ ($1.09 \times 10^{-18}$) | $0.3402$ ($5.70 \times 10^{-20}$) | $-0.0206$ ($0.6819$) |
| **Lag +1 Day** | $0.2625$ ($1.35 \times 10^{-18}$) | $0.3335$ ($3.35 \times 10^{-19}$) | $-0.0139$ ($0.7827$) |
| **Lag +2 Days** | **$0.2638$ ($8.84 \times 10^{-19}$)** | **$0.3424$ ($3.17 \times 10^{-20}$)** | $-0.0102$ ($0.8395$) |
| **Lag +3 Days** | $0.2599$ ($2.98 \times 10^{-18}$) | $0.3243$ ($3.46 \times 10^{-18}$) | $-0.0042$ ($0.9339$) |

* **48-Hour Valley Accumulation & Bowl Trapping:** Both Imphal and Guwahati reach peak Pearson correlation at **Lag +2 Days** ($p < 10^{-18}$) and remain highly significant across the entire 72-hour window (`Lag 0` to `Lag +3`), with bowl-shaped Imphal Valley exhibiting **~30% stronger correlation** than the wider Brahmaputra corridor in Guwahati. Aizawl shows no statistically significant correlation with combined 3-state fire counts ($p > 0.68$), attributed in the workbook to its high-elevation ventilated ridgetop location (~1,132 m), regional vs. local meteorological mismatch, and valid sample constraints ($n = 397$ valid $\text{PM}_{2.5}$ days).

#### 3. Background vs. Active Fire $\text{PM}_{2.5}$ Box-Plot Shifts (`module 2 part 2.xlsx` → `4_Fire_Boxplot`)
* **Guwahati:** Median $\text{PM}_{2.5}$ jumps from `49.21 µg/m³` (`Background`, $n = 986$) to `84.84 µg/m³` (`Active Fire`, $n = 102$), with `Q1` rising from `30.41` to `66.29 µg/m³`.
* **Imphal:** Median $\text{PM}_{2.5}$ rises from `14.16 µg/m³` (`Background`, $n = 597$) to `24.07 µg/m³` (`Active Fire`, $n = 86$).
* **Aizawl:** Median $\text{PM}_{2.5}$ increases from `49.58 µg/m³` (`Background`, $n = 337$) to `63.63 µg/m³` (`Active Fire`, $n = 60$).

#### 4. Welch's Two-Sample $t$-Tests (`module 2 part 3.xlsx` → `Hypothesis Summary`)
| State (Station) | Comparison Test | Fire Group Mean AQI | Normal Group Mean AQI | Net Surge ($\Delta$) | $t$-Statistic | Two-Tail $p$-Value | Statistical Decision ($\alpha = 0.05$) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Assam (Guwahati)** | All Fire Days ($n=438$) vs. Normal ($n=656$) | 172.39 | 126.45 | +45.94 | 8.54 | $4.73 \times 10^{-17}$ | **Significant – Reject $H_0$** |
| **Assam (Guwahati)** | High Fire ($\ge 10$, $n=164$) vs. Normal ($n=656$) | 197.13 | 126.45 | +70.69 | 10.18 | $3.60 \times 10^{-21}$ | **Significant – Reject $H_0$** |
| **Manipur (Imphal)** | All Fire Days ($n=249$) vs. Normal ($n=444$) | 53.41 | 33.06 | +20.34 | 13.27 | $2.74 \times 10^{-35}$ | **Significant – Reject $H_0$** |
| **Manipur (Imphal)** | High Fire ($\ge 10$, $n=102$) vs. Normal ($n=444$) | 60.49 | 33.06 | +27.43 | 12.65 | $6.53 \times 10^{-26}$ | **Significant – Reject $H_0$** |
| **Mizoram (Aizawl)** | All Fire Days ($n=230$) vs. Normal ($n=459$) | 93.41 | 76.84 | +16.57 | 2.01 | $0.0446$ | **Significant – Reject $H_0$** |
| **Mizoram (Aizawl)** | High Fire ($\ge 10$, $n=121$) vs. Normal ($n=459$) | 89.70 | 76.84 | +12.86 | 1.37 | $0.1709$ | **Not Significant – Fail to Reject $H_0$** |

#### 5. Feb–May Burning-Season OLS Dose-Response (`module 2 part 4.xlsx`)
* Across the February–May fire window, `Total_FRP_MW` exhibits statistically significant positive slopes on `CPCB_AQI` in all three states:
  * **Assam (Guwahati, $n = 359$):** Same-day `Total_FRP_MW` slope $= +0.00718$ ($R^2 = 0.0734, p = 1.86 \times 10^{-7}$); 1-day lagged `Lag1_FRP_MW` improves explanatory fit to **$R^2 = 0.1100$** (slope $= +0.00878, p = 1.16 \times 10^{-10}$).
  * **Manipur (Imphal, $n = 292$):** Same-day `Total_FRP_MW` slope $= +0.00080$ ($R^2 = 0.0423, p = 0.00041$); `Lag1_FRP_MW` slope $= +0.00064$ ($R^2 = 0.0278, p = 0.00428$).
  * **Mizoram (Aizawl, $n = 216$):** Same-day `Total_FRP_MW` slope $= +0.00217$ ($R^2 = 0.0713, p = 7.04 \times 10^{-5}$); `Lag1_FRP_MW` slope $= +0.00201$ ($R^2 = 0.0614, p = 0.00024$).

---

## 7. Tools and Technologies

* **Microsoft Excel (Data Analysis ToolPak & Statistical Formulas):** Primary analytical engine used for multi-pollutant CPCB sub-index calculation, date-synchronized calendar alignment, conditional seasonal aggregation (`AVERAGEIFS`), descriptive statistics, 95% confidence intervals, five-number box-plot summaries, lagged cross-correlations (`CORREL`, `TDIST`), Welch's two-sample unequal-variance $t$-tests, OLS linear regressions, and 22 embedded statistical visualizations.
* **Data Sources Integrated in Workbooks:**
  * **Central Pollution Control Board (CPCB / CAAQMS):** Ground-level daily ambient air quality telemetry ($\text{PM}_{2.5}$, $\text{PM}_{10}$, $\text{NO}_2$, $\text{SO}_2$, $\text{CO}$) and CPCB NAQI sub-index breakpoints[cite: 11, 14, 16].
  * **NASA FIRMS (MODIS Collection 6.1):** Spatially clipped daily active thermal hotspot counts (`Fire_Count`) and Fire Radiative Power (`Total_FRP_MW`)[cite: 15, 16].
* **GitHub:** Repository version control, structured data organization, and technical Markdown documentation.

---

## 8. Project Folder Structure

```text
Northeast-India-and-Himalayan-AQI-Analysis/
│
├── README.md                                          # Project overview, methodology, tables & findings
├── Final Fixed Report for Statistics Presentation.pdf # Complete academic manuscript & statistical report
│
├── data/
│   ├── module_1_himalayan_foothills/
│   │   ├── module 1 part 1 .xlsx                      # Seasonal PM2.5 averages, Net Drift Delt
