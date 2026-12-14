# Predictive Analysis of Housing and Rental Prices in German Metropolitan Areas

**Module:** M516 – Business Project in Big Data & AI  
**Institution:** GISMA University of Applied Sciences  
**Project type:** Individual data science and machine learning project  
**Development environment:** Python and Google Colab

## Project overview

This project develops and evaluates a quarterly residential property price forecasting system for Berlin, Munich and Frankfurt, Germany. It uses historical regional property price estimates to compare a naive forecasting baseline with Linear Regression, Random Forest and XGBoost. The analysis covers apartment rentals, apartment sales and house sales and provides historical trends, comparative model performance and eight-quarter price forecasts to support preliminary property market assessment and business planning.

## Project and demonstration links

- **GitHub repository:** https://github.com/Arsh-01-rayat/M516-Housing-Price-Forecasting
- **Dataset source:** https://doi.org/10.7807/immo:redx:puf:v17
- **Video demonstration (3–5 minutes):** 

## 1. Project objectives

- Analyse historical housing and rental price trends in the three selected cities.
- Develop forecasting models using Linear Regression, Random Forest and XGBoost.
- Compare the predictive performance of machine learning models against a naive baseline.
- Generate eight-quarter price forecasts and evaluate their potential relevance to business decision-making.

## 2. Dataset

The project uses the **Regional Real Estate Price Index for Germany (RWI-GEO-REDX V17)**, published by RWI – Leibniz Institute for Economic Research and based on ImmobilienScout24 property listings. The dataset provides quality-adjusted regional listing-based price estimates rather than individual completed transaction prices.

| Attribute | Description |
| --- | --- |
| Dataset version | V17 (Public Use File) |
| Source archive | `RWI-GEO-REDX_PUF_v17.zip` |
| Data frequency | Quarterly |
| Original coverage | Q1 2008 – Q4 2025 (partial) |
| Historical analysis period | Q1 2008 – Q3 2025 |
| Forecast period | Q4 2025 – Q3 2027 |
| Cities | Berlin, Munich and Frankfurt |
| Property categories | Apartment Rental, Apartment Sale and House Sale |
| Original dimensions per selected file | 402 rows × 145 columns |
| Rental price unit | EUR/m²/month |
| Sale price unit | EUR/m² |
| Target variable | `Price` |

Selected district identifiers:

| City | District ID (`kid2019`) |
| --- | --- |
| Berlin | `11000` |
| Munich | `09162` |
| Frankfurt | `06412` |

The notebook automatically extracts the following Excel files from the original archive and reads the worksheet `Distr_RegionEff_abs_quarterly`:

- `RWIGEOREDX_APRENT_V17_PUF_QUARTER_ABS.xlsx`
- `RWIGEOREDX_APPURC_V17_PUF_QUARTER_ABS.xlsx`
- `RWIGEOREDX_HOUPURC_V17_PUF_QUARTER_ABS.xlsx`

The original archive is approximately 162.67 MiB and is not included in the repository. Download it from the official dataset source and follow the provider's access and usage conditions. Do not redistribute the original dataset unless the applicable terms permit it.

## 3. Repository structure

The following is the intended repository structure for the final submission:

```text
M516-Housing-Price-Forecasting/
├── Arshpreet_M516.ipynb     # Complete implementation and saved outputs
├── README.md               # Project documentation and execution guide
├── requirements.txt       # Python dependencies (to be added)
└── .gitignore             # Excludes unnecessary files (if configured)
```

All project code is contained in the Jupyter notebook. A separate Python script or application server is not required. The figures and result tables are displayed within the notebook.

## 4. System architecture and implementation workflow

The solution uses a notebook-based modular architecture rather than a deployed web application. Data processing, modelling, evaluation and output visualisation are implemented within Google Colab.

```mermaid
flowchart TD
    A[Dataset acquisition and loading] --> B[Data cleaning and preparation]
    B --> C[Exploratory data analysis]
    C --> D[Feature engineering]
    D --> E[Chronological data splitting]
    E --> T[Training set]
    E --> V[Validation set]
    E --> S[Testing set]
    T --> M[Machine learning model training]
    M --> H[Validation and hyperparameter selection]
    V --> H
    V --> N[Naive validation baseline]
    N --> H
    H --> R[Refit selected ML configurations on training and validation data]
    R --> J[Independent test evaluation and baseline comparison]
    S --> J
    J --> F[Refit validation-selected models on all complete historical data]
    F --> P[Recursive eight-quarter forecasting]
    P --> O[Result visualisation]
    O --> Q[System testing and reproducibility checks]
```

The test results are used for independent evaluation, not for selecting hyperparameters or changing the validation-based forecasting model choice. The naive baseline uses the most recently observed quarterly price and does not require training.

### Notebook sections

| Step | Implementation stage |
| --- | --- |
| 1 | Environment setup and dataset loading |
| 2 | Dataset understanding |
| 3 | Data cleaning |
| 4 | Data preparation |
| 5 | Exploratory data analysis |
| 6 | Feature engineering |
| 7 | Chronological data splitting |
| 8 | Baseline forecasting |
| 9 | Machine learning and hyperparameter optimisation |
| 10 | Model evaluation |
| 11 | Future price forecasting |
| 12 | Result visualisation |
| 13 | System testing |

## 5. Data preparation and feature engineering

The preprocessing stage removes non-district records, including the weighted mean row, standardises geographical identifiers and checks duplicate records, missing values and invalid numerical entries. Data are transformed from wide to long format and combined across the three property categories.

Although missing prices occur in the broader district datasets, the selected cities have complete quarterly price observations; no price imputation is required. Q4 2025 is flagged as incomplete and excluded from the historical analysis and modelling.

| Processing stage | Observations |
| --- | ---: |
| Prepared dataset, including partial quarter | 648 |
| Complete historical dataset | 639 |
| Final modelling dataset | 603 |
| Number of city–property time series | 9 |
| Number of input features | 13 |

The model inputs comprise four quarterly lag features (`Lag_1` to `Lag_4`), four-quarter rolling mean and standard deviation, previous-quarter percentage growth, sine and cosine seasonal features, a sequential time index and three binary city indicators. Price-derived features use preceding observations only. The first four quarters of each time series are excluded from modelling because sufficient lag history is unavailable.

### Chronological data partitioning

| Partition | Period | Quarters | Observations | Share |
| --- | --- | ---: | ---: | ---: |
| Training | Q1 2009 – Q4 2020 | 48 | 432 | 71.64% |
| Validation | Q1 2021 – Q4 2022 | 8 | 72 | 11.94% |
| Testing | Q1 2023 – Q3 2025 | 11 | 99 | 16.42% |
| **Total** | **Q1 2009 – Q3 2025** | **67** | **603** | **100%** |

## 6. Forecasting models and evaluation

Models are developed separately for each property category using pooled observations from the three cities.

| Model | Purpose |
| --- | --- |
| Naive Forecast | Benchmark using the previous quarter's observed price |
| Linear Regression | Modelling linear relationships |
| Random Forest | Modelling nonlinear relationships through an ensemble of decision trees |
| XGBoost | Modelling complex relationships through gradient-boosted trees |

The notebook evaluates 31 machine learning configurations per property category (one Linear Regression configuration, 12 Random Forest configurations and 18 XGBoost configurations), resulting in 93 configurations across all three categories. The best configuration of each ML algorithm is selected using validation RMSE and refitted on the combined training and validation observations before testing. The final forecasting approach for each category is selected from validation results, including the naive baseline.

Evaluation metrics are Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), Mean Absolute Percentage Error (MAPE) and the coefficient of determination (R²). Test predictions represent one-quarter-ahead forecasts using previously observed prices.

### Test performance (RMSE)

| Model | Apartment Rental | Apartment Sale | House Sale |
| --- | ---: | ---: | ---: |
| **Naive Forecast** | **1.0840** | **105.8671** | **234.3406** |
| Linear Regression | 1.2037 | 204.4262 | 347.9433 |
| Random Forest | 1.2446 | 404.7766 | 539.5714 |
| XGBoost | 1.2685 | 175.7861 | 392.7937 |

Lower RMSE indicates better performance. Rental and sale RMSE values use different price units and should not be compared directly across categories.

### Validation-selected forecasting models

| Property category | Selected model | Validation RMSE |
| --- | --- | ---: |
| Apartment Rental | XGBoost | 0.5428 |
| Apartment Sale | Linear Regression | 147.1306 |
| House Sale | Linear Regression | 353.1538 |

The naive baseline achieved the lowest test RMSE in all three categories. The validation-selected machine learning models therefore did not generalise better than the naive approach on the held-out test period. In addition, all nine city-level R² values for the selected models were negative despite positive pooled R² values. This highlights the importance of assessing city-level performance rather than relying exclusively on aggregated metrics.

## 7. Future price forecasting and outputs

Following test evaluation, validation-selected models are refitted on all complete historical modelling observations. Recursive forecasting uses each predicted price to generate subsequent lag and rolling features. A total of 72 forecasts are produced (three cities × three property categories × eight quarters).

### Q3 2027 forecast summary

| City | Property category | Forecast price | Growth from Q3 2025 (%) |
| --- | --- | ---: | ---: |
| Berlin | Apartment Rental | 13.29 | 0.12 |
| Berlin | Apartment Sale | 4,894.79 | 14.67 |
| Berlin | House Sale | 4,145.13 | 20.52 |
| Frankfurt | Apartment Rental | 14.76 | 0.83 |
| Frankfurt | Apartment Sale | 4,897.98 | 17.18 |
| Frankfurt | House Sale | 5,472.84 | 18.01 |
| Munich | Apartment Rental | 18.21 | 0.24 |
| Munich | Apartment Sale | 6,694.49 | 6.18 |
| Munich | House Sale | 7,041.58 | 10.67 |

Rental forecasts are expressed in EUR/m²/month and sale forecasts in EUR/m². Growth is calculated from the unrounded model values. These are model-generated point estimates relative to the historical dataset cutoff, not verified future market prices.

The notebook displays historical price trends, historical growth comparisons, chronological data partitions, validation and test results, actual-versus-predicted prices, future price trajectories and forecasted growth comparisons. Key result DataFrames include `test_comparison_df`, `selected_city_results_df`, `future_forecast_df`, `forecast_summary_df` and `system_testing_df`.

## 8. Software requirements

The following versions were recorded in the saved notebook output:

| Software/library | Recorded version |
| --- | --- |
| Python | 3.13.18 |
| pandas | 2.2.3 |
| NumPy | 2.4.6 |
| scikit-learn | 1.6.1 |
| XGBoost | 3.4.1 |
| Matplotlib | 3.10.0 |
| Seaborn | 0.13.2 |
| openpyxl | 3.1.5 |

A fixed random state of `42` is used for reproducibility. Google Colab is the intended execution environment; no GPU is explicitly required by the code. The available Colab runtime and library versions may differ from the recorded environment.

## 9. How to run the project

### Step 1 – Open the notebook

Open [Google Colab](https://colab.research.google.com/), select **File → Upload notebook**, and upload `Arshpreet_M516.ipynb` from this repository.

### Step 2 – Set up dependencies

The notebook imports the libraries listed in Section 8. If any required libraries are unavailable, install them in a separate setup cell before running the implementation:

```python
%pip install pandas numpy scikit-learn xgboost matplotlib seaborn openpyxl
```

For closer replication, use the recorded versions where compatible with the runtime, or install from `requirements.txt` once that file has been added. Restart the runtime after installation if required. Dependency compatibility should be checked before final submission.

### Step 3 – Download and upload the dataset

1. Open the official dataset page: https://doi.org/10.7807/immo:redx:puf:v17
2. Obtain the original version 17 Public Use File ZIP archive.
3. Open the **Files** panel in Google Colab and upload the archive directly into `/content/` without extracting it manually.
4. Ensure the filename is exactly `RWI-GEO-REDX_PUF_v17.zip`.

The notebook uses the following paths:

```python
ZIP_PATH = Path("/content/RWI-GEO-REDX_PUF_v17.zip")
DATA_DIR = Path("/content/RWI_Data")
```

The first code cell automatically creates the data directory, extracts the three required Excel files and loads the district-level quarterly worksheet. A new Colab runtime may require the archive to be uploaded again.

### Step 4 – Execute the notebook

Select **Runtime → Run all** and execute the notebook from top to bottom. Check the displayed data summaries, model evaluation tables, graphs, forecast outputs and final system testing results.

If a `FileNotFoundError` occurs, confirm that the original archive is in `/content/` and that its filename and dataset version match the code. If a library import fails, check the environment dependencies before rerunning the notebook.

The saved notebook already contains example execution outputs; running the notebook is necessary to reproduce them in a new environment.

## 10. System testing and reproducibility

The final notebook section checks data integrity, feature completeness, historical lag and rolling feature correctness, chronological separation, model completeness, prediction validity, reproducibility and forecast coverage.

| Testing measure | Saved execution result |
| --- | ---: |
| Total system tests | 27 |
| Passed | 27 |
| Failed | 0 |
| System testing success rate | 100% |
| ML models tested for reproducibility | 9 |
| Reproducible models | 9 |
| Future forecasts | 72 |
| Invalid or duplicate future forecasts | 0 |

These results represent the saved notebook execution. A 100% system testing pass rate indicates that the specified functional checks passed, not that forecasting accuracy is 100%. Reproducibility across different software versions or hardware is not guaranteed.

## 11. Business implications, limitations and future work

The system supports historical market comparisons, preliminary price monitoring and forecasting scenarios. Munich recorded the highest mean prices across the historical property categories, while Berlin recorded the strongest apartment sale and rental growth. The naive baseline provides a stronger empirical benchmark for one-quarter-ahead predictions during the test period.

The implementation is limited to three cities, historical price-derived predictors and a relatively small modelling sample. Socio-economic indicators, property-specific attributes and neighbourhood-level forecasting are outside the implemented scope. Eight-quarter forecasts have not been independently validated over equivalent multi-step horizons and do not include prediction intervals. Recursive prediction errors may accumulate. Forecasts should therefore complement wider market assessments rather than replace them.

Future work may incorporate socio-economic and neighbourhood-level information, additional historical observations, rolling-origin and multi-step backtesting against the naive baseline, and prediction intervals to quantify uncertainty.

## 12. References

- Cerqueira, V., Torgo, L. and Soares, C. (2022) ‘A case study comparing machine learning with statistical methods for time series forecasting: Size matters’, *Journal of Intelligent Information Systems*, 59(2), pp. 415–433. https://doi.org/10.1007/s10844-022-00713-9.
- Krämer, B., Nagl, C., Stang, M. and Schäfers, W. (2023) ‘Explainable AI in a real estate context: Exploring the determinants of residential real estate values’, *Journal of Housing Research*, 32(2), pp. 204–245. https://doi.org/10.1080/10527001.2023.2170769.
- Rostami-Tabar, B. and Mircetic, D. (2023) ‘Exploring the association between time series features and forecasting by temporal aggregation using machine learning’, *Neurocomputing*, 548, article 126376. https://doi.org/10.1016/j.neucom.2023.126376.
- RWI and ImmobilienScout24 (2026) *Regional Real Estate Price Index for Germany – PUF, 2008–11/2025*. Version 17 [Dataset]. https://doi.org/10.7807/immo:redx:puf:v17.
- Sharma, H., Harsora, H. and Ogunleye, B. (2024) ‘An optimal house price prediction algorithm: XGBoost’, *Analytics*, 3(1), pp. 30–45. https://doi.org/10.3390/analytics3010003.

## 13. Academic submission

This repository accompanies the individual M516 project report. The report contains the introduction, system architecture, implementation, challenges and solutions, results, and conclusion and future work. The final report must be submitted as a PDF through Canvas, with the repository and video demonstration links on its first page. The repository and video must be accessible to the assessor, and all required commits must be completed before the assessment deadline. Any permitted use of AI assistance should be disclosed in accordance with the module's confirmed assessment rules.
