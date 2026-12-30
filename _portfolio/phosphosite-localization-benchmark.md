---
title: "Phosphosite Localization Benchmark"
excerpt: "A systematic comparison of ten methods for assigning phosphorylation sites from tandem mass spectra, using public synthetic reference datasets and a biological phosphoproteomics dataset."
collection: portfolio
---

When a peptide contains several candidate serine, threonine, or tyrosine residues, phosphosite localization uses tandem mass spectra to determine which residue carries the phosphorylation. This project systematically evaluates ten methods for making that assignment.

## Evaluation

The benchmark compares PhosphoRS, AScorePro, PTMProphet, LuciPHOr2, MaxQuant, DeepFLR, DeepMS2-phospho, DeepRescore2, PhosSight, and Prosit-PTM. The analysis examines fragment ions that distinguish candidate sites, explores ways to recover additional localization evidence, and evaluates how that evidence can be integrated to rerank candidate sites.

## Datasets

The evaluation uses two primary synthetic reference datasets, six additional synthetic reference datasets, and one biological phosphoproteomics dataset. It focuses on singly phosphorylated peptides with at least two candidate sites.

| Role | Datasets |
| --- | --- |
| Primary synthetic references | [PXD000138](https://www.ebi.ac.uk/pride/archive/projects/PXD000138), [PXD031171](https://www.ebi.ac.uk/pride/archive/projects/PXD031171) |
| Additional synthetic references | Six public datasets listed in the dataset documentation below |
| Biological evaluation | [PXD023665](https://www.ebi.ac.uk/pride/archive/projects/PXD023665) |

## Code and documentation

The GitHub repository provides code and configurations for data preprocessing, method execution, fragment analysis, candidate reranking, external evaluation, and figure generation. The reproducibility guide explains how to set up the external data directory for spectra, third-party tools, model weights, and generated results.

- [GitHub repository](https://github.com/TaoYySC/PhosphoSite-Localization-Benchmark)
- [Methods and evaluation settings](https://github.com/TaoYySC/PhosphoSite-Localization-Benchmark/blob/master/docs/methods.md)
- [Datasets and eligibility criteria](https://github.com/TaoYySC/PhosphoSite-Localization-Benchmark/blob/master/docs/datasets.md)
- [Reproducibility guide](https://github.com/TaoYySC/PhosphoSite-Localization-Benchmark/blob/master/docs/reproducibility.md)
