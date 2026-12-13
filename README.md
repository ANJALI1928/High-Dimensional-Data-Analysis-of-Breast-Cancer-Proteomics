# Breast Cancer Proteomics

MSc research on sparse feature selection in high-dimensional tumour proteomics data. The objective was to identify a smaller, interpretable set of proteins associated with differences between samples when the number of measured features greatly exceeds the sample size.

**Contents:** [Data](#data) · [Methodology](#methodology) · [Original research results](#original-research-results) · [Repository guide](#repository-guide)

## Data

The original analysis involved 42 patients and 8,071 protein measurements, with approximately 40% missing values.

## Methodology

1. **Missing-data imputation:** variance-normalised K-nearest-neighbour imputation.
2. **Dimensionality reduction:** sparse principal component analysis to identify a smaller set of informative protein features.
3. **Clustering:** robust sparse K-means to investigate sample separation and jointly select relevant features.

## Original research results

| Quantity | Reported value |
| --- | ---: |
| Features selected in sparse PCA analysis | 50 |
| Reported variance captured | 97% |
| Proteins selected through robust sparse clustering | 24 |
| Reported classification accuracy | 63% |

These figures come from the original project notes. The variance definition and classification evaluation protocol have not been independently reproduced. The selected proteins are exploratory candidates, not validated clinical biomarkers.

## Repository guide

- [Research file map](docs/repository-map.md): notebooks and R implementations.
- [Dependency audit](docs/dependency-audit.md): missing inputs and machine-specific paths.
- [Artifact hygiene](docs/artifact-hygiene.md): handling local research workspace files.

The R scripts have passed syntax validation. Full reproduction requires the original authorised proteomics data and external statistical implementations described in the dependency audit. The small sample size and substantial missingness limit generalisation.
