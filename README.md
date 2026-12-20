# CDKN2A in Colorectal Cancer: Multi-cohort Survival, Methylation and Single-cell Analysis

A reproducible, pre-specified analysis of CDKN2A in colorectal cancer (CRC)
across bulk transcriptome, DNA methylation and single-cell data.

## What this repository contains
- Survival analysis (Cox PH, Kaplan–Meier, proportional-hazards diagnostics,
  time-varying sensitivity models) of CDKN2A expression in TCGA-COAD
  (n=263–276, 61–67 deaths), with an independent check in GSE39582
  (validation subset n=117; pooled tumour-only n=551, cohort-stratified).
- Methylation analysis of eight 450K CpGs near CDKN2A (TCGA COAD/READ) with
  BH-FDR correction, partial Spearman vs expression, and paired tumour–normal tests.
- Single-cell extension (GSE200997, ~49.9k cells, 23 samples, 16 tumours/7 normals):
  QC + Scrublet, Harmony, Leiden with robustness checks, literature-marker and
  CellTypist annotation, infercnvpy-based malignant/non-malignant calling,
  and patient-level statistics (clustered Poisson GEE, exact permutation,
  bootstrap, leave-one-patient-out). CDKN2A/B are excluded from all feature sets.

## Key findings (stated conservatively)
- Higher CDKN2A expression shows a modest association with worse OS in TCGA-COAD
  (HR per 1 SD ≈ 1.23–1.30; attenuated after age/stage adjustment).
- The association did NOT replicate in the independent GSE39582 validation subset
  (HR ≈ 1.07, p = 0.65); pooled cohort-stratified estimates are supportive but
  are sensitivity analyses only.
- In single-cell data, tumour-vs-normal differences are consistent in direction
  but based on very few matched patients (n=5 pairs) and are exploratory.

## Limitations
- Gene-level CDKN2A expression is not p16-specific; the methylation probes do not
  cover the full p16 promoter. Associations are not evidence of causality, silencing or mediation.
- Small numbers of events and matched pairs; PH assumption violated in unadjusted model.

## Reproducibility
Fixed seeds, pinned dependencies, provenance/checksum logs, and saved result tables.
