# Drought Response Across Rice Genetic Backgrounds

### Shared and genotype-specific drought responses in rice, with a sorghum rhizosphere microbiome pilot

This project reanalyses two public *Oryza sativa* root drought microarray datasets to identify drought-response genes and pathways shared across contrasting rice genotypes, and those specific to sensitive or tolerant backgrounds. Keeping both datasets root-specific allows each genotype to be analysed independently (drought vs. well-watered control within its own dataset) before comparing DEG lists and pathways across studies—avoiding batch, platform, and genetic-background confounding. A small sorghum rhizosphere 16S microbiome pilot is included as supporting, hypothesis-generating context; it is not paired with the rice experiments.

> **Status:** Work in progress — rebuilt from scratch with verified sample metadata. Results will be added dataset by dataset, with code, figures, interpretation, and limitations.

## Research question

Which drought-response genes and pathways are shared across rice genetic backgrounds, and which are genotype-specific?

## Datasets

| Accession | Species / tissue | Genotypes | Conditions | Platform | Samples |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GSE78504** | *Oryza sativa*, root | IR64, 481-B, OsNAM Event 2, Vandana | Drought vs. well-watered | Agilent microarray (`GPL21470`) | 23* |
| **GSE92883** | *Oryza sativa* Indica, root | IR20 (sensitive), Nootripathu (tolerant) | Control vs. drought | Affymetrix microarray (`GPL2025`) | 8 |
| **PRJNA435634 (subset)** | *Sorghum bicolor*, rhizosphere soil | WT (cultivar not stated per BioSample) | Drought vs. watered | Illumina MiSeq 16S V3–V4 | 4 runs, pilot |

*\*Note: `OsNAM Event 2` well-watered control in `GSE78504` has 2 biological replicates (`replicate 1` and `replicate 3`), resulting in 23 samples total rather than 24.*

### Verified sample metadata
* [`data/metadata/GSE78504_samples.csv`](data/metadata/GSE78504_samples.csv)
* [`data/metadata/GSE92883_samples.csv`](data/metadata/GSE92883_samples.csv)
## Author

Sonia Saravanan — M.Tech Biotechnology, bioinformatics
[LinkedIn](https://www.linkedin.com/in/Sonia-saravanan)
