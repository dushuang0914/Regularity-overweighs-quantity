# Regularity Overweighs Quantity

This repository provides supporting research materials for the manuscript *Regularity Overweighs Quantity: Predicting Academic Performance of College Students by Mining Exercise and Meal Data*, submitted to BMC Public Health.
This repository provides the analytical datasets and IBM SPSS Modeler workflow to facilitate the reproducibility and independent verification of the CHAID regression analyses reported in this study.

The workflow includes data input, variable specification, decision tree modelling, model scoring, and automated calculation of regression performance metrics.

## Repository contents

- **Research dataset (CHAID.xlsx):** The dataset used for the reported analyses, subject to institutional data-sharing and privacy requirements.
- **IBM SPSS Modeler workflow (CHAID.str):** The analytical workflow used for the corresponding machine learning analyses.

<img width="583" height="535" alt="image" src="https://github.com/user-attachments/assets/757bcc67-436d-4107-becb-096b215cde44" />


## Reproducibility

This repository provides the analytical datasets and IBM SPSS Modeler workflow used to examine the associations between physical activity, dietary behaviours, and academic performance among university students.


### Variables

| Variable | Description |
|----------|-------------|
| AX | Average running duration |
| RX | Regularity of activity |
| TX | Total number of activities |
| AY | Average meal amount |
| TY | Total number of meals |
| RY | Regularity of meals |
| A1 | Compulsory course score |
| A2 | Optional course score |


### Model configuration

The CHAID regression models use the following settings:

| Parameter | Setting |
|-----------|---------|
| Algorithm | CHAID |
| Significance level for splitting | 0.05 |
| Significance level for merging | 0.05 |
| Bonferroni adjustment | Enabled |
| Minimum parent node size | 2% |
| Minimum child node size | 1% |
| Maximum number of iterations | 100 |

All six behavioural indicators are included as input variables. Academic performance is treated as a continuous target variable.


### Model performance evaluation

The embedded evaluation script calculates four regression performance metrics by comparing observed academic scores with the corresponding model predictions.

| Metric | Full name | Interpretation |
|--------|-----------|----------------|
| MSE | Mean Squared Error | Average squared prediction error |
| RMSE | Root Mean Squared Error | Square root of the mean squared prediction error |
| MAE | Mean Absolute Error | Average absolute prediction error |
| R² | Coefficient of Determination | Proportion of variation explained relative to a mean-only baseline |

The workflow is designed to generate two performance evaluation tables.

| Output | Description |
|--------|-------------|
| A1 Metrics | Evaluation of compulsory course performance |
| A2 Metrics | Evaluation of optional course performance |

Double-click A1 and A2 Metrics node, and click "Run" button. Each output table contains the valid sample size (N), MSE, RMSE, MAE, and R². 

### Scope of reproducibility

The provided workflow supports the inspection and evaluation of the saved CHAID regression models.

When the original model-development datasets are used for scoring, the resulting metrics represent in-sample model performance.

A licensed installation of IBM SPSS Modeler is required to execute the workflow. Compatibility with other software versions has not been independently verified.

## Software requirements

IBM SPSS Modeler 18.0 is required to open the `.str` workflow file.

The exact software version, data input paths, preprocessing requirements, and analysis settings should be documented before public release.

## Data availability

Data access is subject to institutional authorization and applicable privacy requirements.
