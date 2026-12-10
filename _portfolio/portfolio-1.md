---
title: "PhosLoc-Transport"
excerpt: "A direction-aware framework for mapping phosphorylation-dependent transcription factor localization.<br/><img src='/images/phosloc-transport-fig1.jpg' alt='PhosLoc-Transport overview figure'>"
collection: portfolio
header:
  teaser: phosloc-transport-fig1.jpg
---

<img src="/images/phosloc-transport-fig1.jpg" alt="PhosLoc-Transport overview figure" style="max-width: 100%; height: auto;">

**PhosLoc-Transport** is a two-stage computational framework for prioritizing transcription factor phosphosites that may regulate nuclear transport.

**GitHub:** [https://github.com/TaoYySC/phosloc-transport](https://github.com/TaoYySC/phosloc-transport)

## Overview

The framework combines sequence-based and structure-aware machine learning to connect phosphorylation sites with subcellular localization changes and downstream transcriptional regulation.

| Module | Task |
|--------|------|
| Localization-Regulatory Classifier | Identifies candidate localization-regulatory phosphosites |
| Localization Direction Classifier | Predicts nuclear accumulation vs. cytoplasmic redistribution |
| CPTAC analysis | Validates predicted nuclear accumulation-associated sites |

## Key features

- Integrates local sequence, central phosphosite, and AlphaFold-derived structural features
- Two-stage prediction pipeline for regulatory potential and localization direction
- CPTAC-based validation against tumor multi-omics target-gene regulation
- Reproducible training, prediction, and analysis workflows with documented run settings

## Highlights

- Built a curated benchmark of transcription factor phosphosites with localization-related evidence
- Achieved AUROC of 0.827 on a filtered held-out benchmark
- Integrated CPTAC phosphoproteomic, proteomic, and RNA-seq data for downstream validation

## Associated manuscripts

**Direction-aware mapping of phosphorylation-dependent transcription factor localization**<br>
**Authors:** Tao Yang, Yiqi Li, Kailin Tang, Menghuan Zhang*<br>
**Journal:** *Molecular & Cellular Proteomics (MCP)*<br>
**Status:** Under review

This manuscript describes the direction-aware framework implemented in PhosLoc-Transport. A public paper or preprint link is not available yet while the manuscript is under review.

### A standardized multi-species lysine lactylome for leakage-aware benchmarking of lactylation site predictors

**Authors:** Yiqi Li, Yueyao Wu, Yizhi Zhang, Tao Yang, Kailin Tang, Jing Zhang*, Menghuan Zhang*<br>
**Journal:** *Genomics, Proteomics & Bioinformatics (GPB)*<br>
**Status:** Under review

### Cancer mutations perturb phosphosite-centered degradation signals to reshape tumor protein abundance

**Authors:** Yizhi Zhang, Jin Lin, Xu Chen, Tao Yang, Yiqi Li, Jing Zhang*, Menghuan Zhang*<br>
**Journal:** *Genomics, Proteomics & Bioinformatics (GPB)*<br>
**Status:** Under review

Public paper or preprint links for these manuscripts are not available yet. Links will be added when available.

Processed data and model artifacts are available on [Zenodo (DOI: 10.5281/zenodo.21064685)](https://doi.org/10.5281/zenodo.21064685).
