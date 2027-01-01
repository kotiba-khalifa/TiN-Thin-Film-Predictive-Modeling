
# Statistical Analysis and Predictive Modeling of TiN Thin-Film Properties

## Project Overview

An independent materials engineering case study combining statistical analysis, Python and physics-informed predictive modeling to investigate the relationships between reactive magnetron sputtering parameters and titanium nitride (TiN) thin-film properties.

## Objectives

- Investigate process–composition–property relationships.
- Identify the principal predictors of TiN thin-film properties.
- Develop physically interpretable regression models.
- Evaluate predictive performance and model limitations.

## Dataset

The dataset consists of 10 experimental observations obtained from published research.

### Input Variables

- Nitrogen flow rate (sccm)
- Sputtering power (W)
- Sputtering pressure (Pa)

### Target Properties

- Film thickness (nm)
- N:Ti atomic ratio
- Electrical resistivity (Ω·m)

## Methodology

- Data preprocessing and variable selection
- Exploratory data analysis (EDA)
- Pearson correlation analysis
- Physics-informed feature engineering
- Simple and multiple linear regression
- Statistical hypothesis testing
- Residual diagnostics
- Leave-one-out cross-validation (LOOCV)

## Correlation Analysis

![Pearson correlation matrix](correlation_matrix.png)

Pearson correlation matrix showing the relationships between sputtering process parameters and TiN thin-film properties.

## Physics-Informed Modeling

A derived variable representing the deviation from ideal TiN stoichiometry was introduced:

**D = |N:Ti − 1|**

This feature improved the linear representation of the composition–resistivity relationship.

An indirect prediction framework was developed:

**Nitrogen flow → N:Ti atomic ratio → Stoichiometric deviation → Electrical resistivity**

![Physics-informed feature engineering](feature_engineering.png)

Relationship between log-transformed electrical resistivity, N:Ti atomic ratio and stoichiometric deviation.

## Key Results

| Predicted property | In-sample R² | CV R² |
|---|---:|---:|
| Film thickness | 0.874 | 0.481 |
| N:Ti atomic ratio | 0.911 | 0.787 |
| Log electrical resistivity | 0.715 | 0.297 |

- Nitrogen flow and sputtering power were identified as significant predictors of film thickness.
- Nitrogen flow was the dominant predictor of film composition.
- Stoichiometric deviation exhibited a strong correlation with log-transformed electrical resistivity (r = 0.939).
- The indirect resistivity model reduced cross-validated RMSE by 42.3% compared with direct multiple linear regression.

### Predictive Performance

![Experimental versus predicted values](predictive_performance.png)

Comparison of in-sample fitted values and leave-one-out cross-validation predictions for the three selected models.

## Limitations

The models represent a preliminary predictive framework. The small dataset, restricted experimental design and systematic residual patterns limit their generalizability.

Additional experiments and independent validation are required before practical process optimization.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn

## Project Files

- [Technical Report](TiN_Technical_Report.pdf)
- [Python Analysis Notebook](TiN_Analysis.ipynb)
- [Experimental Dataset](TiN_thin_film_real_experimental_data.csv)

## Data Source

Xia, Y.; Wang, D. (2025). Effect of Sputtering Process Parameters on Physical Properties and Electron Emission Level of Titanium Nitride Films. Inorganics, 13(6), 201.

https://doi.org/10.3390/inorganics13060201

The dataset was compiled from the original publication. This project represents an independent secondary statistical analysis. No additional laboratory experiments were conducted.

## Author

Kotiba Khalifa

Independent technical portfolio project — Materials Engineering and Applied Statistics.
