---
title: "PhosLoc-Transport"
excerpt: "A framework for predicting phosphorylation-dependent transcription factor localization. Research areas: protein phosphorylation, machine learning, and cancer multi-omics. Status: ongoing.<br/><img src='/images/phosloc-transport-fig1.jpg' alt='PhosLoc-Transport overview figure' loading='lazy'>"
collection: portfolio
header:
  teaser: phosloc-transport-fig1.jpg
---

<img src="/images/phosloc-transport-fig1.jpg" alt="Overview of the PhosLoc-Transport prediction and multi-omics analysis framework" style="max-width: 100%; height: auto;">

**PhosLoc-Transport** is a two-stage computational framework for prioritizing transcription factor phosphosites that may regulate nuclear transport.

## Overview

Phosphorylation can affect whether transcription factors accumulate in the nucleus or redistribute to the cytoplasm. PhosLoc-Transport addresses two questions: which phosphosites may regulate localization, and which direction of localization change they may be associated with.

## Methodology

The framework combines sequence-based and structure-aware machine learning with cancer multi-omics analysis.

| Module | Task |
|--------|------|
| Localization-Regulatory Classifier | Identifies candidate localization-regulatory phosphosites |
| Localization Direction Classifier | Predicts nuclear accumulation vs. cytoplasmic redistribution |
| CPTAC phospho-hotspot analysis | Examines associations between localization-linked phospho-hotspots and target-gene regulation |

The two-stage pipeline integrates local sequence, central phosphosite, and AlphaFold-derived structural features. Downstream CPTAC analysis groups sites into phospho-hotspots and examines nuclear or cytoplasmic localization associations with target-gene activation or repression using a four-arm, two-sided analysis.

The public repository provides prediction, training, and analysis workflows with documented run settings. The companion resource TFLocPhos supports browsing predictions.

## Personal Contribution

- Curated transcription factor phosphosites through literature review and manual validation, and assigned localization direction labels.
- Developed the two-stage PhosLoc-Transport framework and evaluated its predictions on a filtered held-out benchmark.
- Integrated CPTAC phosphoproteomic, proteomic, and RNA-seq data to examine associations with transcription factor target-gene expression.

## Results

- Built a curated benchmark of transcription factor phosphosites with localization-related evidence
- Achieved AUROC of 0.827 on a filtered held-out benchmark
- Integrated CPTAC phosphoproteomic, proteomic, and RNA-seq data for downstream validation

## Technologies

Python, PyTorch, PyTorch Geometric, scikit-learn, XGBoost, protein language model representations, and AlphaFold-derived structural features.

## Project Status

Ongoing. The associated manuscript is under review.

## Resources

- [Code repository](https://github.com/TaoYySC/phosloc-transport)
- [Processed data and model artifacts on Zenodo](https://doi.org/10.5281/zenodo.23262124)
- [Browse predictions in TFLocPhos](https://compbio-zhanglab.org/tflocphos/)
- [Publications]({{ '/publications/' | relative_url }})

Code is available in the repository; large processed data bundles and model artifacts are distributed separately through Zenodo. Reproducing the workflows requires the corresponding data bundles and documented configurations.

### Associated manuscript

**Direction-aware mapping of phosphorylation-dependent transcription factor localization**<br>
**Status:** Under Review

This manuscript describes the direction-aware framework implemented in PhosLoc-Transport. A public paper or preprint link is not available yet.
