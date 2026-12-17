# Research Methodology

## 1. Study Design

This project will use a public-data-based, exploratory bioinformatics approach to investigate the expression patterns, prognostic associations and functional relationships of five selected genes in prostate adenocarcinoma.

**Cancer type:** Prostate adenocarcinoma  
**Dataset:** TCGA-PRAD  
**Genes:** MAPK14, CSNK1D, CSNK1E, NAMPT and MAT2A

## 2. Gene Expression Analysis

**Platforms:** GEPIA2 and UALCAN

- Compare gene expression between tumour and normal prostate tissue.
- Examine available clinical subgroups, including Gleason score where supported.
- Record expression values, statistical results, sample information and analysis settings.
- Export relevant plots.

## 3. Survival Analysis

**Platform:** GEPIA2

- Generate Kaplan–Meier survival curves for the selected genes.
- Record the survival endpoint, expression-group cutoff, hazard ratio and log-rank p-value where available.
- Interpret associations cautiously and avoid treating them as evidence of causation.

## 4. Protein Expression Analysis

**Platform:** Human Protein Atlas

- Examine available protein-expression evidence in normal and prostate cancer tissues.
- Record staining intensity, percentage of stained cells and antibody information where available.
- Note missing or unavailable evidence.

## 5. Protein Interaction Network Analysis

**Platform:** STRING

- Submit the five selected genes.
- Select *Homo sapiens* as the organism.
- Record the interaction confidence threshold and network settings.
- Examine reported functional associations and network structure.

## 6. Functional Enrichment Analysis

**Platform:** Enrichr

- Submit the selected gene set.
- Explore Gene Ontology Biological Process, KEGG and Reactome libraries.
- Record enrichment terms, adjusted p-values and overlapping genes.
- Treat results as exploratory because the submitted gene set is small.

## 7. Data Documentation

For every analysis, record:

- Platform and database
- Access date
- Dataset or cohort
- Parameters and thresholds
- Sample information, where available
- Statistical results
- Exported figures
- Relevant observations and limitations

## 8. Planned Outputs

- Gene-expression comparison figures
- Kaplan–Meier survival plots
- Protein-expression evidence summary
- STRING interaction network
- Functional enrichment summary
- Consolidated gene comparison table
- Final research report

## 9. Limitations

TCGA-PRAD primarily represents primary prostate adenocarcinoma and is not a dedicated treatment-resistant cohort. The analysis cannot independently establish drug resistance, causal mechanisms or clinical treatment response.

Public database results may also differ in sample composition, data processing and available clinical annotations.

## 10. Project Status

**Current status:** Project planning and GitHub documentation.

Experimental or computational analyses have not yet been completed.
