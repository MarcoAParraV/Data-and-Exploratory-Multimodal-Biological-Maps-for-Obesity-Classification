
# Beyond Questionnaires: Incremental Predictive Value of Gut Microbiome Data and Exploratory Multimodal Biological Maps for Obesity Classification

## Overview

This repository contains the Python notebooks and supporting results for a study evaluating the incremental predictive value of gut microbiome data beyond questionnaire information for adult obesity classification.

The study also explores the construction of multimodal biological maps to identify, compare, and prioritize intra- and cross-modal relationships.

## Authors

- Marco Antonio Parra-Vilchis
- Elivier Armando Reyes Dávila
- Jesús Eduardo Morales Guzmán

Tecnológico de Monterrey, Mexico.

## Research Objectives

- Evaluate whether gut microbiome data improve obesity classification beyond questionnaire information.
- Compare linear, nonlinear, latent, and neural multimodal learning approaches.
- Compare joint and dual neural fusion architectures under comparable capacity and hyperparameter search budgets.
- Construct and compare biological feature maps.
- Identify stable intra- and cross-modal relationships.
- Prioritize candidate associations for future biological investigation.

## Dataset

This study uses publicly available data from the American Gut Project (AGP), Qiita study 10317.

- Data repository: https://ftp.microbio.me/AmericanGut/latest/
- Original publication: https://pmc.ncbi.nlm.nih.gov/articles/PMC5954204/

The experiments use the 2017 data release, including the following files:

- `04-meta/ag-cleaned.txt`
- `08-collapsed/100nt/10k/ag-fecal.biom`

Download and extract the corresponding data folders into the same directory as the notebooks.

### Study Cohorts

| Cohort | Participants | Obesity cases |
|---|---:|---:|
| Primary analysis | 3,888 | 460 |
| Pregnancy-record sensitivity analysis | 3,832 | 453 |

The study evaluates current BMI-defined obesity rather than predicting its future onset.

## Repository Structure

The repository contains five notebooks designed to be executed sequentially.

| Notebook | Description |
|---|---|
| 1. Data Audit | Data quality assessment, sample matching, and preliminary cohort selection. |
| 2. First Experiments | Predictive model evaluation, nested cross-validation, bootstrap analysis, and biological map construction. |
| 3. Pregnancy Sensitivity | Sensitivity analysis excluding participants with missing pregnancy records. |
| 4. Biological Maps Analysis | Graph comparison, stability assessment, signed Jaccard similarity, and consensus relationship identification. |
| 5. Biological Relationships Validation | Exploratory statistical evaluation and prioritization of candidate cross-modal associations. |

## Predictive Models

The following approaches are evaluated:

- Elastic-Net logistic regression.
- Regularized XGBoost.
- Multi-Omics Factor Analysis Plus (MOFA+).
- Late fusion (stacking).
- Joint neural fusion.
- Dual neural fusion.

The input modalities are identified as:

- **Q:** Questionnaire information.
- **M:** Gut microbiome information.
- **QM:** Questionnaire and gut microbiome information.

A total of 12 model-input configurations are evaluated.

## Experimental Protocol

- Five-fold outer cross-validation.
- Five repetitions.
- Three-fold inner cross-validation.
- Twelve hyperparameter candidates per configuration.
- Training-only preprocessing and feature selection.
- No missing-value imputation.
- Fixed base random seed: 42.
- 2,000 paired participant-level bootstrap resamples.

Average Precision (AP) is the primary evaluation metric.

Additional metrics include AUROC, F1-score, sensitivity, specificity, positive predictive value, negative predictive value, balanced accuracy, Brier score, and calibration measures.

## Biological Maps

Five feature-map representations are constructed:

1. Spearman correlation.
2. Spearman correlation with CLR-transformed microbiome data.
3. MOFA+ latent factor loadings.
4. Joint neural sensitivity gradients.
5. Dual neural sensitivity gradients.

Nodes represent microbial lineages or questionnaire features.

Edges represent signed similarities between feature representations.

The graphs include three relationship types:

- **MM:** Microbiome–microbiome.
- **QQ:** Questionnaire–questionnaire.
- **MQ:** Microbiome–questionnaire.

Stable edges require an absolute similarity of at least 0.30 and recurrence with the same sign in at least 80% of the outer training folds.

These thresholds are exploratory methodological choices, not biologically validated cutoffs.

## Main Results

### Incremental Predictive Value

| Model | Q AP | QM AP | AP gain | 95% bootstrap interval |
|---|---:|---:|---:|---:|
| Elastic-Net | 0.2670 | 0.3125 | 0.0455 | [0.0216, 0.0706] |
| XGBoost | 0.2639 | 0.3192 | 0.0553 | [0.0291, 0.0824] |
| MOFA+ | 0.2214 | 0.2314 | 0.0100 | [-0.0141, 0.0333] |

Elastic-Net and XGBoost showed positive incremental classification value within the evaluated cohort.

Dual neural fusion did not outperform Joint in Average Precision under the evaluated experimental conditions.

### Biological Relationship Prioritization

- 76 consensus cross-modal edges.
- 59 grouped candidate hypotheses.
- 55 statistically evaluable hypotheses.
- 33 hypotheses passing all four adjusted association screens.

These findings support computational hypothesis prioritization rather than independent biological validation.

## Installation

A Python 3.12 environment with Jupyter is recommended.

Install the required libraries:

```bash
pip install jupyter numpy pandas scipy scikit-learn matplotlib h5py xgboost mofapy2 torch threadpoolctl networkx statsmodels plotly
```

The predictive experiment notebooks record package versions and experimental settings in their generated `protocol.json` files.

Use the recorded versions when reproducing the reported experiments.

## Reproducing the Experiments

1. Clone or download this repository.
2. Download and extract the American Gut Project data.
3. Install the required Python libraries.
4. Open Jupyter from the repository directory.
5. Execute Notebook 1 to reproduce the data audit.
6. Execute Notebook 2 in `FULL` mode.
7. Execute Notebook 3 in `FULL` mode.
8. Retain the results ZIP archives generated by Notebooks 2 and 3.
9. Execute Notebook 4 using the corresponding primary and sensitivity results archives.
10. Execute Notebook 5 using the biological maps analysis archive generated by Notebook 4.

The `QUICK` mode is intended only for testing the code and must not be used to reproduce publication results.

Keep all required input and output files in the expected locations specified in the notebooks.

## Supplementary Figures

The final section of Notebook 2 generates additional precision-recall and calibration figures using previously saved predictions.

It automatically searches for completed FULL primary experiments. If multiple experiments are available, the user can select the corresponding run.

The generated files are:

- `pr_bootstrap.pdf`
- `pr_bootstrap.png`
- `calibration_curves.pdf`
- `calibration_curves.png`

These figures compare Elastic-Net Q and Elastic-Net QM.

Precision-recall confidence bands are pointwise 95% bootstrap intervals conditional on the saved predictions.

Calibration curves use ten equal-width probability bins, excluding empty bins.

Both figures use participant-level probabilities averaged across the five outer cross-validation repetitions.

No model retraining is required when the corresponding predictions are already available locally.

## Reproducibility

The notebooks use relative paths, fixed random seeds, shared cross-validation partitions, and recorded experimental configurations.

The workflow exports results tables, graph edges, model evaluation metrics, experimental protocols, and supplementary visualizations.

Minor numerical differences may occur across operating systems, hardware configurations, and library versions.

## Limitations

- Cross-sectional observational data.
- Complete-case selection and potential selection bias.
- Self-reported questionnaire information and BMI-related limitations.
- Microbiome compositionality and unresolved taxonomy.
- Lack of independent external validation.
- Exploratory candidate discovery and statistical evaluation using the same cohort.

The results do not establish causality, biological mechanisms, prospective diagnostic performance, or clinical utility.

## Future Work

- Attribution sanity checks.
- Density-adjusted graph comparisons.
- Literature-based investigation of prioritized relationships.
- Independent validation of intra- and cross-modal associations.
- Further development of multimodal biological mapping methods.

## Data Availability

Original data are available through the American Gut Project repository.

Researchers should obtain the source data directly from the original provider and follow its applicable data-use conditions.

Participant-level data and predictions should be regenerated locally.

## Citation

If you use this repository, please cite the associated manuscript:

Parra-Vilchis, M. A., Reyes Dávila, E. A., and Morales Guzmán, J. E.

"Beyond Questionnaires: Incremental Predictive Value of Gut Microbiome Data and Exploratory Multimodal Biological Maps for Obesity Classification."

## Acknowledgments

We acknowledge the American Gut Project, its researchers, and all participants who contributed to the original study.
