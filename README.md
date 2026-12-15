# Adult ADHD Screening Analytics

**Martin Schulte | Data Analytics Capstone — portfolio edition**

An exploratory Python analysis of associations between adult ADHD screening scores and related psychological measures using CogReal 2.0. The project translates a research question into a reproducible participant-level analysis and documents the limitations of its findings.

## Project at a glance

| Metric | Value |
|---|---:|
| Raw observations | 12,650 |
| Original variables | 262 |
| Unique participants | 563 |
| Research questions | 5 |

## Research Questions

1. **Distribution:** How are adult ADHD screening scores (ASRS) distributed across the sample?
2. **Depression:** How strongly are ASRS scores associated with depressive symptoms (QIDS and MADRS)?
3. **Anxiety:** How strongly are ASRS scores associated with anxiety symptoms (OASIS)?
4. **Functional Impairment:** Is there an association between ASRS scores and functional impairment (SDS)?
5. **Comparative Analysis:** Which of the selected psychological measures exhibit the strongest associations with ASRS scores?

## Skills demonstrated

- Python, pandas, Jupyter Notebook and Matplotlib
- Data ingestion, validation and participant-level deduplication
- Missing-value assessment and descriptive statistics
- Exploratory data analysis and Pearson correlation
- Data visualization, reproducibility and methodological interpretation

## Key findings

![Correlation chart](results/asrs_correlations.png)

| Measure | Pearson r with ASRS |
|---|---:|
| QIDS | 0.390 |
| MADRS | 0.366 |
| SDS | 0.344 |
| OASIS | 0.329 |
| AQ | 0.219 |
| RAND emotional well-being | -0.262 |
| RAND social functioning | -0.306 |
| WHOQOL psychological | -0.321 |

The original analysis retains the first recorded row for each participant. A supplementary portfolio-edition sensitivity check compares first- and last-row selections because a small number of repeated scores differ; the largest absolute difference in the reported correlations is approximately 0.0026. This is not a substitute for validating measurement timing.

## Explore or reproduce

Open [clinical_screening_analysis.ipynb](clinical_screening_analysis.ipynb) to view the executed analysis and aggregate outputs directly in GitHub.

To reproduce locally:

1. Download `df_merged_all.csv` from the original dataset page below.
2. Create a `data` directory in the project root and place the CSV there.
3. From the project root, install dependencies: `python -m pip install -r requirements.txt`.
4. Run `jupyter notebook` and open `clinical_screening_analysis.ipynb`. Run all cells in order.

The raw participant-level data are deliberately not redistributed in this repository.

## Data source

Hardikar, Samyogita; Mullholland, Bridget; Wallace, Raven; Chitiz, Louis; Macdonald-Roach, Martha; Smallwood, Jonathan (2025). *CogReal 2.0*. Mendeley Data, V1. https://doi.org/10.17632/4vstg35mnd.1

Original dataset: https://data.mendeley.com/datasets/4vstg35mnd/1. Consult the source's terms and documentation before using the data.

The original dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data were processed and aggregated for this analysis.

## Limitations

This is an exploratory cross-sectional analysis, not a medical device or diagnostic model. ASRS is a screening measure, not a clinically confirmed diagnosis. Correlation does not establish causality or validate the heuristic weights of the earlier proof of concept. Predictive model evaluation (including ROC-AUC, sensitivity and specificity) is future work, not a result of this notebook.

## Portfolio edition

Adapted from the original XDi capstone for public presentation: English documentation, portable file paths, corrected cell execution order and an additional sensitivity check. The original correlation results are retained. The portfolio edition was prepared with AI-assisted editing; the author should review and be able to explain all changes before publication.
