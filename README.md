# ML-Based Side-Channel Leakage Detection in CRYSTALS-Kyber (PQC)

A machine learning pipeline for detecting and localizing side-channel leakage in CRYSTALS-Kyber (ML-KEM) NTT implementations on embedded hardware.

---

## Overview

CRYSTALS-Kyber is a post-quantum key encapsulation mechanism standardized by NIST. While mathematically secure, its hardware implementations can leak sensitive information through power consumption during execution.

This project analyzes power traces collected from a Kyber NTT execution and:
- Establishes CPA (Correlation Power Analysis) as a baseline attack
- Localizes leakage to specific NTT Montgomery multiplications via correlation-based POI selection
- Trains ML classifiers to detect leakage
- Evaluates a targeted POI-suppression countermeasure

---

## Repository Structure

```
kyber-side-channel-analysis/
│
├── kyber.ipynb          # Main analysis notebook
├── requirements.txt         # Python dependencies
└── README.md
```

---

## Methodology

### 1. Data Collection
- 3,000+ power traces collected from Kyber NTT execution on embedded hardware
- Each trace: 640 time samples capturing Hamming Weight leakage

### 2. CPA Baseline Attack
- Correlation Power Analysis applied across 256 polynomial coefficients
- Leakage confirmed in NTT Montgomery multiplication intermediates

### 3. POI Selection & Leakage Localization
- For each of 256 coefficients, computed Pearson correlation between power samples and the Hamming Weight of the Montgomery multiplication intermediate value `(a * sk * R_inv) mod Q`
- Top 50 highest-correlation (coefficient, time-sample) pairs selected as Points of Interest (POIs)
- POIs map directly to NTT Montgomery multiplication operations

### 4. ML Classification
- **Random Forest** — 300 estimators, trained on top-50 POI features
- **SVM** — RBF kernel, C=100, trained on scaled POI features
- Binary classification: leaking vs. secure trace segments

### 5. Countermeasure Evaluation
- Targeted Gaussian noise injection at POI time points
- Cross-noise generalization tested across 3K (moderate noise) and 15K (high noise) datasets

---

## Results

| Model | Pre-Mitigation Accuracy | Post-Mitigation Accuracy |
|-------|------------------------|--------------------------|
| Random Forest | 77% | 53.67% |
| SVM | 69.17% | 53.83% |

- **Leakage score reduction**: ~72% after targeted POI suppression
- Post-mitigation accuracy approaches random chance (50%), confirming countermeasure effectiveness

---

## Setup & Usage

### Requirements
```bash
pip install -r requirements.txt
```

### Run
Open `kyber.ipynb` in Jupyter and run cells sequentially.

> **Note:** The dataset (power traces, polynomials, secret key) is not included in this repository as it was provided as part of the IIT Kanpur Hardware Security Challenge (HSC). The notebook structure and methodology are fully documented for reproducibility.

---

## Dependencies

```
numpy
pandas
scipy
scikit-learn
matplotlib
seaborn
```

---

## Context

- Conducted as part of the **IIT Kanpur Hardware Security Challenge (HSC)** on ML-KEM (CRYSTALS-Kyber)
- Extended with ML pipeline and countermeasure analysis


---

## Author

**Santhosh Kandagatla**  
B.Tech CSE (Cybersecurity), Geethanjali College of Engineering and Technology 
santhoshkandsgatla786@gmail.com
