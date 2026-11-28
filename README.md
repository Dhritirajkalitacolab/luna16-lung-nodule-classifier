# Lung Nodule Classifier — LUNA16

**Status: in progress (data acquired and verified; preprocessing not started).** This README describes exactly what is built and what isn't — nothing here is overstated.

## What this is

A CT lung nodule classifier built on the LUNA16 dataset, a curated subset of LIDC-IDRI: 888 CT scans with 1,186 annotated nodules (≥3 mm), a list of candidate locations, and a standard FROC evaluation protocol. The scans are distributed as MetaImage files (`.mhd` header + `.raw` voxel data), not DICOM.

The task is LUNA16's **false-positive reduction** task: for each candidate location, decide whether it is a nodule or not.

## What's done

- Project design and evaluation plan (below)
- Dataset acquisition from the official LUNA16 Zenodo records: complete — all 10 subsets downloaded and MD5-verified
  - Sources: "LUNA16 Part 1/2" (version 3, doi:10.5281/zenodo.3723295) for `subset0`–`subset6` and the label files; "LUNA16 Part 2/2" for `subset7`–`subset9`
  - All 14 downloaded files (`subset0`–`subset9`, `annotations.csv`, `candidates_V2.zip`, `evaluationScript.zip`, `seg-lungs-LUNA16.zip`) match the MD5 checksums published on Zenodo
  - `subset0` unpacked: 89 scans (178 `.mhd` + `.raw` files)

## What's next

- **Preprocessing** — load each scan with SimpleITK, convert annotation coordinates from world (mm) to voxel indices using the scan's origin, spacing and direction, resample to isotropic spacing, clip intensities to a lung Hounsfield-unit window, and extract fixed-size patches centered on each candidate.
- **Scan-level cross-validation** — the 10 LUNA16 subsets are used as the 10 folds, so candidates from one scan never appear in both training and test data.
- **Classical baseline first** — a PyRadiomics feature set plus gradient boosting, deliberately built *before* any deep learning. The CNN trained afterward has to beat this baseline to justify its added complexity — if it doesn't, that's a reportable finding, not a failure.
- **CNN training**, evaluated with the official LUNA16 FROC protocol: sensitivity at 1/8, 1/4, 1/2, 1, 2, 4 and 8 false positives per scan, summarised as the CPM score (the average of those seven sensitivities).
- **Deployment**: FastAPI behind Docker, with CI and drift monitoring, mirroring the pattern already built and shipped in the TCGA-LUAD project (see [github.com/Dhritirajkalitacolab](https://github.com/Dhritirajkalitacolab)).

## Why the baseline-before-CNN order

The same discipline used on the TCGA-LUAD project — never assert a model works without a real point of comparison. Here, that means a classical model has to be run and beaten before a CNN's result means anything.

## Stack (planned in full)

Python · SimpleITK · PyRadiomics · scikit-learn (gradient boosting) · PyTorch (CNN) · Docker · FastAPI

**Research/portfolio use only.**
