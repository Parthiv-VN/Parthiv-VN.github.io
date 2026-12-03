---
title: "KRAS Mutations and Overall Survival in Pancreatic Cancer: A TCGA-PAAD Analysis"
date: 2026-12-03
categories: [Cancer Research, Biology, Data Science]
tags: [pancreatic cancer, TCGA-PAAD, KRAS, survival analysis, Kaplan-Meier, bioinformatics]
---

# KRAS Mutations and Overall Survival in Pancreatic Cancer

## Introduction

Pancreatic ductal adenocarcinoma (PDAC) is an aggressive cancer with substantial differences in clinical outcomes between patients. One of the most frequently altered genes in pancreatic cancer is **KRAS**, which encodes a signaling protein involved in pathways that regulate cell growth and survival.

KRAS is a well-known driver gene in pancreatic cancer. However, identifying a common cancer-associated mutation does not automatically tell us whether patients with that mutation have shorter or longer overall survival. To explore this question, I used publicly available The Cancer Genome Atlas (TCGA) pancreatic adenocarcinoma (PAAD) data to compare overall survival between patients classified as KRAS-mutated and KRAS wild-type.

This project uses mutation calls and curated survival information to build a patient-level dataset, estimate Kaplan–Meier survival curves, and perform a log-rank test.

## Research question

**Do patients with a qualifying KRAS mutation in the TCGA-PAAD cohort have a different overall-survival distribution from patients classified as KRAS wild-type?**

The analysis is exploratory. It compares two groups and does not adjust for other clinical or molecular characteristics.

## Data sources

Two UCSC Xena datasets were used:

1. **MC3 mutation data — `PAAD_mc3.txt`:** mutation-level records from the TCGA MC3 unified mutation-call dataset. The file contains sample identifiers, gene names, mutation effects, and other mutation annotations.
2. **Curated survival data — `PAAD_survival.txt`:** patient-level clinical outcome data, including overall-survival status (`OS`) and overall-survival time (`OS.time`).

The survival dataset includes multiple curated endpoints. This analysis uses only overall survival (`OS` and `OS.time`).

- [UCSC Xena: PAAD MC3 mutation dataset](https://xenabrowser.net/datapages/?dataset=mc3%2FPAAD_mc3.txt&host=https%3A%2F%2Ftcga.xenahubs.net)
- [UCSC Xena: PAAD curated survival dataset](https://xenabrowser.net/datapages/?dataset=survival%2FPAAD_survival.txt&host=https%3A%2F%2Ftcga.xenahubs.net)

## Methods

### 1. Defining KRAS mutation status

The mutation dataset was filtered to include records for **KRAS**. Nonsilent mutation records were used to identify patients with a qualifying KRAS alteration. In the executed dataset, the qualifying KRAS records were annotated as `Missense_Mutation`.

A patient was classified as **KRAS-mutated** if at least one qualifying KRAS mutation was recorded. Patients without a qualifying KRAS mutation record were classified as **KRAS wild-type** for this comparison.

The mutation file contained 120 qualifying KRAS mutation records, representing 118 unique patients. The difference between mutation records and patients occurs because a patient can have more than one mutation record.

### 2. Converting sample identifiers to patient identifiers

TCGA sample barcodes can identify individual tumor samples, while survival records are organized by patient. To align the two datasets, the first 12 characters of each sample barcode were used as the patient identifier.

This step prevents multiple sample-level records from being treated as separate patients in the survival analysis.

### 3. Preparing the survival data

The curated survival table was reduced to the overall-survival fields:

- `OS.time`: overall-survival follow-up time, in days.
- `OS`: event indicator, where `1` represents death and `0` represents a censored observation.

Survival records were checked for duplicate patient identifiers. The executed analysis reported no patients with conflicting duplicate survival records. Patients without usable overall-survival information were not included in the final comparison.

### 4. Merging mutation and survival information

KRAS mutation status was merged with the overall-survival table using the patient identifier. The final analysis contained 185 patients with usable survival information:

- 118 KRAS-mutated patients
- 67 KRAS wild-type patients

### 5. Kaplan–Meier survival analysis

Kaplan–Meier curves were used to estimate overall survival in each mutation group. The median overall survival was calculated for each group when estimable.

A log-rank test was used to test whether the two observed survival distributions differed. The p-value evaluates evidence against the null hypothesis that the groups have the same survival distribution. It does not measure the size or clinical importance of a difference.

## Results

### Cohort and mutation counts

The mutation file contained 30,927 mutation records across 12 columns. After filtering for qualifying KRAS nonsilent mutation records:

- **120** qualifying KRAS mutation records were identified.
- These records represented **118 unique patients**.
- The qualifying mutation class observed in the output was `Missense_Mutation`.

After merging mutation status with usable overall-survival information, **185 patients** were included in the analysis.

| KRAS group | Patients | Deaths | Censored observations |
|---|---:|---:|---:|
| KRAS-mutated | 118 | 75 | 43 |
| KRAS wild-type | 67 | 25 | 42 |
| **Total** | **185** | **100** | **85** |

A censored observation means that a death event was not recorded during the available follow-up period. It does not mean that the patient was known to have survived indefinitely.

### Kaplan–Meier survival curves

The Kaplan–Meier analysis compares the estimated probability of remaining alive over time for the KRAS-mutated and KRAS wild-type groups.

<div class="figure-card">
    <picture>
        <source srcset="/notebooks/PAAD_KRAS_Kaplan_Meier.png" type="image/png">
        <img src="../notebooks/PAAD_KRAS_Kaplan_Meier.png" alt="Kaplan–Meier overall-survival curves comparing KRAS-mutated and KRAS wild-type patients in the TCGA-PAAD cohort">
    </picture>
    <div class="figure-caption">
        <strong>Figure 1 — Kaplan–Meier Overall Survival by KRAS Mutation Status.</strong>
        Comparison of estimated overall-survival probabilities for 118 patients classified as KRAS-mutated and 67 patients classified as KRAS wild-type in the TCGA-PAAD cohort. Median overall survival was 518 days in the KRAS-mutated group and 1,332 days in the wild-type group; the log-rank test indicated a statistically significant difference between the observed survival distributions (p = 0.000268185).
    </div>
</div>

The median overall-survival estimate was:

| KRAS group | Median overall survival |
|---|---:|
| KRAS-mutated | **518 days** |
| KRAS wild-type | **1,332 days** |

In this cohort, the estimated median overall survival was 814 days shorter in the KRAS-mutated group than in the KRAS wild-type group. This is a descriptive difference between the two groups in this dataset; it should not be interpreted as the amount of survival time caused or lost because of KRAS mutation.

### Log-rank test

The log-rank test produced the following output:

| Statistic | Result |
|---|---:|
| Log-rank test statistic | 13.2805 |
| Log-rank p-value | **0.000268185** |

The p-value is below the commonly used 0.05 threshold. Therefore, the analysis provides statistical evidence that the overall-survival distributions differed between the KRAS-mutated and KRAS wild-type groups in this TCGA-PAAD sample.

The lower median survival in the KRAS-mutated group indicates that the observed difference favored the KRAS wild-type group. The p-value alone, however, does not establish clinical importance or explain why the groups differed.

## Interpretation

In this TCGA-PAAD analysis, **185 patients** were included, with **118 classified as KRAS-mutated** and **67 classified as KRAS wild-type**. The Kaplan–Meier analysis and median survival estimates indicate worse observed overall survival in the KRAS-mutated group. Median overall survival was **518 days** in the KRAS-mutated group compared with **1,332 days** in the wild-type group, a descriptive difference of 814 days. The log-rank test produced a p-value of **0.000268185** (test statistic = **13.2805**), providing evidence of a difference between the two observed survival distributions. This result is statistically significant at the conventional 0.05 level, but the p-value does not measure the clinical importance of the difference. The comparison was not adjusted for potential confounders such as age, tumor stage, grade, resection status, treatment, performance status, comorbidities, or molecular subtype. A frequently altered driver gene does not automatically predict an individual patient's outcome because its effect may depend on tumor context, co-occurring alterations, treatment, and disease stage. In addition, patients without a qualifying KRAS mutation record were classified as wild-type, so incomplete mutation detection or coverage could affect group assignment.

## Limitations

- **Observational comparison:** This analysis cannot establish that KRAS mutation causes a difference in overall survival.
- **No multivariable adjustment:** Age, tumor stage, grade, treatment, resection status, performance status, comorbidities, and other prognostic factors were not controlled for.
- **Mutation coverage:** Patients without a qualifying KRAS mutation record were classified as wild-type. This classification assumes that the mutation dataset adequately captures relevant tumor mutations for those patients.
- **Sample versus patient identifiers:** Multiple mutation records or tumor samples can belong to one patient. The analysis uses patient-level status so that patients are not counted multiple times in the survival comparison.
- **Mutation definition:** The qualifying KRAS records in this run were annotated as `Missense_Mutation`. Other mutation classes or filtering choices could produce different group assignments.
- **Primary-tumor filtering:** If the notebook restricts mutation calls to primary tumor samples (sample type 01), that restriction affects which mutation records are counted. The notebook's filtering setting should be documented alongside any future rerun.
- **Cohort size and representativeness:** The final cohort contains 185 patients with usable survival information. TCGA-PAAD is a relatively modest cohort and may not represent all people diagnosed with pancreatic cancer.
- **Follow-up and censoring:** The analysis includes 100 recorded deaths and 85 censored observations. Estimates are affected by the available follow-up and censoring patterns.
- **Endpoint and units:** The outcome analyzed was overall survival. `OS.time` was treated as days, consistent with the dataset's time scale; it is important to preserve this unit when interpreting the median estimates.
- **Statistical versus clinical significance:** A small log-rank p-value indicates evidence of a difference in survival distributions, not proof that the difference is clinically meaningful or independent of other variables.

## Conclusion

In this TCGA-PAAD cohort, patients classified as KRAS-mutated had a shorter estimated median overall survival than patients classified as KRAS wild-type. The log-rank test indicated a statistically significant difference between the observed survival distributions. These findings support further investigation of the relationship between KRAS status and pancreatic cancer outcomes, but they do not establish causation. A larger cohort and multivariable survival model incorporating clinical factors would be needed to determine whether KRAS status is independently associated with overall survival.

## Reproducibility and files

The analysis was performed in the accompanying Jupyter Notebook using the UCSC Xena MC3 mutation and curated survival datasets.

Expected project files:

```text
project/
├── PAAD_Mutation_Overall_Survival_KRAS.ipynb
├── PAAD_KRAS_Survival_Blog_Post.md
├── PAAD_KRAS_Kaplan_Meier.png
├── PAAD_KRAS_patient_level_survival_analysis.csv
└── data/
    ├── mc3_PAAD_mc3.txt
    └── survival_PAAD_survival.txt
```

Files generated by the notebook:

- `PAAD_KRAS_Kaplan_Meier.png` — Kaplan–Meier survival plot.
- `PAAD_KRAS_patient_level_survival_analysis.csv` — merged patient-level survival and KRAS mutation-status table.

## AI-use statement

AI assistance was used to help organize the analysis, explain code, and edit the presentation of the results. Dataset selection, analysis execution, and reported numerical outputs should be checked against the original data and executed notebook. AI assistance was not used as a substitute for the underlying TCGA data or statistical calculations.

## References

1. The Cancer Genome Atlas Research Network. *Integrated Genomic Characterization of Pancreatic Ductal Adenocarcinoma*. **Cancer Cell**. 2017;32(2):185–203.e13. [https://doi.org/10.1016/j.ccell.2017.07.007](https://doi.org/10.1016/j.ccell.2017.07.007)
2. Liu J, et al. *An Integrated TCGA Pan-Cancer Clinical Data Resource to Drive High-Quality Survival Outcome Analytics*. **Cell**. 2018;173(2):400–416.e11. [https://doi.org/10.1016/j.cell.2018.02.052](https://doi.org/10.1016/j.cell.2018.02.052)
3. UCSC Xena. [TCGA-PAAD MC3 mutation dataset](https://xenabrowser.net/datapages/?dataset=mc3%2FPAAD_mc3.txt&host=https%3A%2F%2Ftcga.xenahubs.net).
4. UCSC Xena. [TCGA-PAAD curated survival dataset](https://xenabrowser.net/datapages/?dataset=survival%2FPAAD_survival.txt&host=https%3A%2F%2Ftcga.xenahubs.net).
