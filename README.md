# Exoplanet Dataset Creation (Kepler & TESS)

## 1. Objective
To collect labelled stellar light curves from the Kepler and TESS missions for training and evaluating machine learning models for exoplanet detection.

---

## 2. Kepler Dataset Creation

### Dataset Source
- **Source:** NASA Exoplanet Archive
- **Catalogue:** Kepler Objects of Interest (KOI)
- **File:** `cumulative_2026.11.28_23.06.50.csv`

### Label Selection

| Catalogue Disposition | Dataset Label |
|---|---|
| CONFIRMED | Planet |
| FALSE POSITIVE | Non-Planet |
| CANDIDATE | Excluded initially |

### Target Identification
- `kepid` is used to identify the Kepler target (KIC ID).
- The catalogue provides the reference classification.
- Targets with conflicting dispositions are checked before selection.

### Light Curve Download
- **Library:** Lightkurve
- Kepler light curves are searched and downloaded using the target KIC ID.
- The downloaded FITS files contain time and stellar flux measurements.

### Storage Location
`C:\Major_project\dataset\Kepler`

---

## 3. TESS Dataset Creation

### Dataset Source
- **Platform:** Hugging Face
- **Dataset:** [Exoplanet Transit Detection Dataset](https://huggingface.co/datasets/bingbangboom/exoplanet-transit-detection)
- **Purpose:** Obtain target IDs and reference labels for TESS light-curve collection.

### Label Selection

| Dataset Label | Meaning |
|---|---|
| PLANET | Planet-labelled target |
| FALSE_POSITIVE | Non-Planet-labelled target |

### Target Identification
- TESS targets are identified using their TIC IDs.
- The dataset provides labels and original source references.
- Label confidence and candidate status are checked before final selection.

### Dataset Download

```python
from datasets import load_dataset

dataset = load_dataset("bingbangboom/exoplanet-transit-detection")

dataset.save_to_disk(
    r"C:\Major_project\dataset\TESS_HF_Dataset"
)

print("Dataset downloaded and saved!")
```

### Light Curve Download
- Original TESS light curves can be retrieved using Lightkurve.
- The target TIC IDs and source references are used to locate the original FITS data.
- The downloaded FITS files contain time and stellar flux measurements.

### Storage Location
`C:\Major_project\dataset\TESS`

---

## 4. Dataset Folder Structure

```text
C:\Major_project\dataset
│
├── Kepler
│   ├── Planet
│   └── Non-Planet
│
├── TESS
│   ├── Planet
│   └── Non-Planet
│
└── TESS_HF_Dataset
    └── Hugging Face dataset
```

---

## 5. Dataset Preparation
- Planet and Non-Planet targets are collected separately.
- FITS files are used to obtain stellar time-series flux measurements.
- Each target is identified using its mission-specific ID.
- Candidates and ambiguous labels are handled carefully.
- Targets are separated by star ID during training, validation and testing to avoid data leakage.

---

## 6. Final Purpose
The collected Kepler and TESS light curves will be preprocessed and used to train machine learning models to detect exoplanet transit signals and evaluate model performance across different space missions.
