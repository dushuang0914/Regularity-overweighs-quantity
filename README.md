# Regularity Overweighs Quantity

This repository provides supporting research materials for the manuscript *Regularity Overweighs Quantity: Predicting Academic Performance of College Students by Mining Exercise and Meal Data*, submitted to BMC Public Health.

## Repository contents

- **Research dataset (CHAID.xlsx):** The dataset used for the reported analyses, subject to institutional data-sharing and privacy requirements.
- **IBM SPSS Modeler workflow (CHAID.str):** The analytical workflow used for the corresponding machine learning analyses.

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

### Scope of reproducibility

The provided workflow covers the CHAID regression analyses for compulsory and optional course performance. The classification analyses conducted using Orange Data Mining are outside the scope of this workflow.


A licensed installation of IBM SPSS Modeler is required to execute the workflow. Compatibility with other software versions has not been independently verified.
## Software requirements

IBM SPSS Modeler 18.0 is required to open the `.str` workflow file.

The exact software version, data input paths, preprocessing requirements, and analysis settings should be documented before public release.

## Data availability

Data access is subject to institutional authorization and applicable privacy requirements.
