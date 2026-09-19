# Lung Nodule Classifier — LUNA16

**Status: in progress.** This README describes exactly what's built and what isn't — nothing here is overstated.

## What this is

An end-to-end CT lung nodule classifier built on the LUNA16 dataset (a curated subset of LIDC-IDRI with candidate annotations and a standard FROC evaluation protocol).

## What's done

- **DICOM preprocessing** — parsing raw CT scans, Hounsfield-unit windowing to normalize tissue density values, and extracting fixed-size patches centered on candidate nodule locations.

## What's next

- **Classical baseline first** — a PyRadiomics feature set plus gradient boosting, deliberately built *before* any deep learning. The CNN trained afterward has to beat this baseline to justify its added complexity — if it doesn't, that's a reportable finding, not a failure.
- **CNN training**, evaluated by FROC (the standard free-response ROC metric for nodule detection — sensitivity at fixed false-positive rates per scan).
- **Deployment**: FastAPI behind Docker, with CI and drift monitoring, mirroring the pattern already built and shipped in the [TCGA-LUAD project](../tcga-luad-survival-analysis).

## Why the baseline-before-CNN order

The same discipline used on the TCGA-LUAD project — never assert a model works without a real point of comparison. Here, that means a classical model has to be run and beaten before a CNN's result means anything.

## Stack (planned in full)

Python · PyRadiomics · scikit-learn (gradient boosting) · PyTorch (CNN) · Docker · FastAPI

**Research/portfolio use only.**
