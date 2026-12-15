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

## Results and interpretation

The following findings answer the five research questions using the participant-level sample (n = 563). All nine selected questionnaire scores are complete after deduplication; no imputation was required.

### RQ1 — Distribution of ADHD screening scores

ASRS scores span all seven observed score levels (0–6), with a mean of 2.97, a median of 3 and a standard deviation of 1.77. The middle 50% of scores lies between 2 and 4, and the most frequent score is 2 (107 participants). The distribution shows substantial variation in screening responses rather than concentration at a single score. This provides a useful basis for examining associations with other symptom dimensions, but it does not establish ADHD prevalence or diagnostic status.

### RQ2 — Association with depressive symptoms

QIDS (r = 0.390) and MADRS (r = 0.366) show the strongest positive linear associations with ASRS among the selected measures. Participants with higher ADHD screening scores tend to report or exhibit greater depressive symptom severity. The similar direction of the two depression measures supports the descriptive pattern across instruments, although neither measure independently identifies ADHD or establishes whether depression precedes or follows ADHD-related symptoms.

### RQ3 — Association with anxiety

OASIS is positively associated with ASRS (r = 0.329). Higher ADHD screening scores tend to coincide with greater anxiety severity and related impairment. The association is moderate and suggests that anxiety is a relevant accompanying dimension to investigate, rather than a specific indicator of ADHD.

### RQ4 — Association with functional impairment

SDS shows a positive association with ASRS (r = 0.344), indicating that participants with higher screening scores tend to experience greater functional impairment. This is relevant to the original screening hypothesis because symptom burden and difficulties in everyday functioning can be examined together. The association does not establish that ADHD causes the impairment.

### RQ5 — Comparative analysis

Depressive symptoms (QIDS and MADRS) have the largest observed correlations in absolute magnitude, followed by functional impairment (SDS) and anxiety (OASIS). AQ shows a smaller positive association (r = 0.219). Psychological quality of life (WHOQOL, r = -0.321), social functioning (RAND, r = -0.306) and emotional well-being (RAND, r = -0.262) show negative associations: higher ASRS scores tend to coincide with poorer well-being and functioning. The ordering is descriptive; differences between correlation coefficients have not been formally tested.

### Overall conclusion

The findings provide exploratory empirical support for the original proof-of-concept hypothesis that adult ADHD screening characteristics can be studied alongside depressive symptoms, anxiety and functional impairment. However, the associations are modest to moderate, non-specific and cross-sectional. They cannot establish undiagnosed ADHD, validate heuristic screening weights or demonstrate predictive performance. The next step would be to test a prespecified multivariable model against a clinically confirmed ADHD reference outcome, assess confounding and evaluate performance on independent data.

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
