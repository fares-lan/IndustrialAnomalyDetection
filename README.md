# Industrial Anomaly Detection

![Python](https://img.shields.io/badge/Python-3776AB) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C) ![Anomalib](https://img.shields.io/badge/Anomalib-5368A6) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626) ![Computer%20Vision](https://img.shields.io/badge/Computer%20Vision-555555)

Bachelor’s thesis research: **Analysis of methods for detecting anomalies in images**, TU Dortmund University (2025). Author: Fares Landoulsi.

## Overview

This research investigates how data augmentation affects unsupervised industrial anomaly detection using PatchCore and PaDiM through Anomalib and PyTorch. PatchCore uses a memory bank of normal patch features and nearest-neighbor scoring; PaDiM models local feature distributions and uses Mahalanobis distance. The experiments examine image-level detection and pixel-level localization on the capsule categories of MVTec AD and VisA.

## Repository structure

| File | Purpose |
|---|---|
| `notebooks/patchcore_mvtec.ipynb` | PatchCore / MVTec AD |
| `notebooks/patchcore_visa.ipynb` | PatchCore / VisA |
| `notebooks/padim_mvtec.ipynb` | PaDiM / MVTec AD |
| `notebooks/padim_visa.ipynb` | PaDiM / VisA |
| `results/thesis_metrics.csv` | Reported results from thesis Tables 6.1–6.4 |
| `requirements.txt` | Reconstructed historical dependencies |

## Experimental approach

Compare baseline experiments with photometric, geometric, occlusion and mixed-sample augmentations, including ColorJitter, GaussianBlur, RandomAffine, RandomErasing, RandomRotation, ElasticTransform, Mixup and CutMix. Evaluate image and pixel AUROC and F1 scores.

## Selected reported results

| Model / dataset | Baseline image AUROC | Baseline pixel AUROC |
|---|---:|---:|
| PatchCore / MVTec AD | 0.9769 | 0.9876 |
| PatchCore / VisA | 0.7183 | 0.9771 |
| PaDiM / MVTec AD | 0.8660 | 0.9825 |
| PaDiM / VisA | 0.6303 | 0.9374 |

These are thesis-reported capsule-category results, not full-dataset averages or newly reproduced measurements. The complete reported table is available in the CSV. Some VisA PatchCore entries duplicate MVTec values; the original notebook also contains duplicated outputs and a final cell that uses MVTec rather than VisA. Treat those entries as unresolved, not independently validated findings. Cutout and GridMask rows are reported in the thesis but corresponding runs have not been established in the supplied notebooks.

### Baseline performance comparison

| Model / dataset | Baseline image AUROC |
|---|---|
| PatchCore / MVTec AD | `████████████████████` 97.69% |
| PaDiM / MVTec AD | `█████████████████░░░` 86.60% |
| PatchCore / VisA | `██████████████░░░░░░` 71.83% |
| PaDiM / VisA | `█████████████░░░░░░░` 63.03% |

Higher is better. These are historical thesis-reported capsule-category measurements, not newly reproduced results.

## Qualitative results

The following original figures are reproduced from the thesis, Chapter 6, page 47 (Figures 6.3 and 6.4). Both show the MVTec AD capsule class.

### PatchCore

![PatchCore original images, ground-truth masks and anomaly heatmaps](results/visualizations/patchcore_mvtec.png)

*Figure 6.3 — Top: input images; middle: ground-truth masks; bottom: predicted heatmaps.*

### PaDiM

![PaDiM capsule examples](results/visualizations/padim_mvtec.png)

*Figure 6.4 — Examples illustrating spatial localization limitations, as described in the thesis.*

## Getting started

Use an isolated Python environment. The original notebooks specify Anomalib 2.0.0b2, NumPy below 2.0 and timm 1.0.10. The reconstructed dependency list is not a tested lockfile.

```bash
python -m venv .venv
# Activate the environment (Windows PowerShell: .venv\Scripts\Activate.ps1)
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Obtain the datasets from their official providers under their respective terms. Open a notebook and review its setup and experiment cells before running. Some historical tutorial and export cells require additional input images or model artifacts (not included). GPU resources may be needed. No end-to-end execution has been verified.

## Provenance and limitations

This repository is a curated archive of the available thesis notebooks, not a confirmed final submission snapshot. Original experiment logic and tutorial credits are retained; notebook outputs and environment metadata were cleared, Colab image paths made relative, and a malformed installation command corrected. Historical API compatibility, duplicated results, and dataset selection need review before claiming reproducibility. The signed thesis, datasets and model weights are excluded. Publication rights for third-party tutorial code and datasets must be checked before public release.

## References

- Anomalib: https://github.com/openvinotoolkit/anomalib
- PatchCore: Roth et al., Towards Total Recall in Industrial Anomaly Detection (2022).
- PaDiM: Defard et al., PaDiM: a Patch Distribution Modeling Framework for Anomaly Detection and Localization (2021).
- MVTec AD dataset: https://www.mvtec.com/company/research/datasets/mvtec-ad
- VisA dataset: https://github.com/amazon-science/spot-diff
- PatchCore paper: https://arxiv.org/abs/2106.08265
- PaDiM paper: https://arxiv.org/abs/2011.08785
- PyTorch: https://pytorch.org/
- Original tutorial references are retained in the notebooks.

## Author

**Fares Landoulsi** — B.Sc. Computer Science, TU Dortmund University.

Bachelor’s thesis research (2025) · [GitHub profile](https://github.com/fares-lan)


## Third-party materials

See [Third-party notices](THIRD_PARTY_NOTICES.md) for dataset attribution, software licenses and outstanding publication considerations. The MVTec-derived figures are subject to CC BY-NC-SA 4.0.
