# Data Dictionary

This document defines the biological, clinical
and statistical variables relevant to the project.

## 1. Project Identifiers

| Term | Meaning |
|---|---|
| TCGA-PRAD | The Cancer Genome Atlas prostate adenocarcinoma cohort |
| Gene symbol | Official short name of a gene |
| MAPK14 | Gene encoding p38 alpha MAP kinase |
| CSNK1D | Gene encoding casein kinase 1 delta |
| CSNK1E | Gene encoding casein kinase 1 epsilon |
| NAMPT | Gene involved in NAD salvage metabolism |
| MAT2A | Gene involved in S-adenosylmethionine synthesis |

## 2. Expression Analysis

| Variable | Meaning |
|---|---|
| Tumour | Cancer tissue sample |
| Normal | Non-tumour tissue sample |
| Expression level | Measured abundance of gene expression |
| Log2 fold change | Logarithmic measure of expression difference |
| TPM | Transcripts per million |
| p-value | Statistical evidence against a null hypothesis |
| Adjusted p-value | p-value corrected for multiple testing |

## 3. Survival Analysis

| Variable | Meaning |
|---|---|
| Overall survival (OS) | Time until death from any cause |
| Disease-free survival (DFS) | Time until recurrence or another defined disease event |
| Kaplan-Meier curve | Estimate of survival probability over time |
| Hazard ratio (HR) | Relative event rate between comparison groups |
| Log-rank test | Test comparing survival distributions |
| Censoring | Incomplete follow-up where the event has not been observed |

## 4. Protein Expression

| Variable | Meaning |
|---|---|
| Immunohistochemistry (IHC) | Method used to detect proteins in tissue |
| Staining intensity | Qualitative strength of staining |
| Antibody | Reagent used to detect a target protein |
| Tissue specificity | Differences in protein expression across tissues |

## 5. Network and Pathway Analysis

| Variable | Meaning |
|---|---|
| Protein interaction | Functional or physical association between proteins |
| Interaction score | Confidence measure for a STRING association |
| Gene Ontology (GO) | Framework for classifying gene functions |
| KEGG | Database of biological pathways |
| Reactome | Curated database of biological pathways |
| Enrichment | Overrepresentation of a biological category in a gene set |

## 6. Documentation Rule

All statistical values, units, thresholds,
sample sizes and analysis parameters must be
recorded with their original source.

Definitions will be refined if the selected
platforms use different terminology.
