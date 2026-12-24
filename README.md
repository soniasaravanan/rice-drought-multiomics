# Drought Response Across Rice Genetic Backgrounds

### Shared and genotype-specific drought responses in rice, with a sorghum rhizosphere microbiome pilot

This project reanalyses three public *Oryza sativa* drought
transcriptomics datasets — two root microarray studies and one seedling
RNA-seq study — to identify drought-response genes and pathways shared
across contrasting rice genotypes, and those specific to sensitive,
tolerant or mutant backgrounds. A small sorghum rhizosphere 16S
microbiome pilot is included as supporting, hypothesis-generating
context; it is not paired with the rice experiments.

> **Status:** Work in progress — rebuilt from scratch with verified sample
> metadata. Results will be added dataset by dataset, with code, figures,
> interpretation and limitations.

## Research question

Which drought-response genes and pathways are shared across rice genetic
backgrounds, and which are genotype-specific?

## Datasets

| Accession | Species / tissue | Genotypes | Conditions | Platform | Samples |
|---|---|---|---|---|---:|
| GSE78504 | *Oryza sativa*, root | IR64, 481-B, OsNAM Event 2, Vandana | Drought vs well-watered | Affymetrix microarray | 23 |
| GSE92883 | *Oryza sativa*, root | IR20 (sensitive), Nootripathu (tolerant) | Control vs drought | Affymetrix microarray | 8 |
| GSE242459 | *Oryza sativa*, seedling | MH63, osbzip72 mutant | Control vs drought | Illumina RNA-seq | 12 |
| PRJNA435634 (subset) | *Sorghum bicolor*, rhizosphere soil | WT (cultivar not stated per BioSample) | Drought vs watered | Illumina MiSeq 16S V3–V4 | 4 runs, pilot |

Full sample-level metadata: [`data/sample_metadata.csv`](data/sample_metadata.csv)

## Planned analyses

1. **GSE92883** — sensitive IR20 vs tolerant Nootripathu root drought response.
2. **GSE78504** — root drought response across four rice genotypes.
3. **GSE242459** — MH63 vs osbzip72 mutant seedling drought response.
4. **Cross-dataset synthesis** — shared themes: ABA/NCED family, water
   transport, osmoprotection, protection and growth suppression.
5. **Microbiome pilot** — sorghum rhizosphere 16S taxonomy, presented as a
   methods pilot because the four selected runs share one BioSample per
   condition and are not independent biological replicates.

## Methods

- Microarray: GEO series matrix, log2 check, limma linear models with
  genotype × condition design where sample numbers allow.
- RNA-seq: FASTQ QC, trimming, alignment/quantification, DESeq2.
- Microbiome: QIIME 2, DADA2 denoising, taxonomy assignment, composition
  plots. No differential-abundance statistics on the four-run pilot.
- Annotation: RAP-DB, Gene Ontology, InterPro.
- Significance: Benjamini–Hochberg adjusted p-values; effect sizes reported
  as log2 fold change. Thresholds are stated with every result table.

## Repository structure

```text
data/       Sample metadata and data-access notes (no raw FASTQ/CEL files)
scripts/    Reproducible analysis scripts
results/    DEG tables and summary outputs
figures/    Volcano plots, heatmaps, taxonomy charts
docs/       Analysis plan and interpretation notes
```

## Limitations

- The three rice datasets come from different studies, tissues, platforms
  and drought treatments, so cross-dataset comparison is thematic, not a
  single combined statistical model.
- The sorghum microbiome data are from a different species and an unpaired
  design. They cannot prove that microbes caused rice gene-expression
  changes, or that rice genes recruited the observed microbes.
- GSE242459 is an RNA-seq subseries; no H3K9ac/ChIP analysis is claimed
  unless companion data are analysed separately.

## Data credit

All data are public. Original submitters and publications are credited in
[`docs/data_sources.md`](docs/data_sources.md). No raw sequencing files are
redistributed in this repository.

## Author

Sonia Saravanan — M.Tech Biotechnology, bioinformatics
[LinkedIn](https://www.linkedin.com/in/Sonia-saravanan)
