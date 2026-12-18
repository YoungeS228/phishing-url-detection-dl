# Assignment 1 — Data preparation and MLP-based intrusion detection (CIC-IDS2017)

DLC — Deep Learning in Cybersecurity, Astana IT University (2026–2027)
Team: **Sanzhar Mustafin, Olzhas Daikenov**

Binary intrusion detection (BENIGN vs attack) on the **CIC-IDS2017** network flow dataset: a PyTorch MLP with a residual block compared with Logistic Regression and HistGradientBoosting on identical leakage-free splits.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YoungeS228/phishing-url-detection-dl/blob/main/notebooks/Assignment1_CICIDS2017_Mustafin_Daikenov.ipynb)

## What is inside
| Part | Content |
|---|---|
| A | EDA (classes, NaN, ±Inf, constant columns, duplicates), leakage audit, 70/15/15 split by capture blocks with zero overlap, train-only scaling |
| B | Logistic Regression and HistGradientBoosting, tuned on validation, timed |
| C | PyTorch MLP (BatchNorm, GELU, Dropout, residual block), weighted BCE, AdamW, early stopping on PR-AUC, validation threshold |
| D | 3-seed benchmark (mean ± std), regime shift on the unseen DDoS day, error analysis |

## How to run
Open the notebook in Google Colab with the badge above and click **Runtime → Run all**. The 8 CSV files (~885 MB) download automatically from a Hugging Face mirror of the official files. About 20 minutes on a free CPU runtime.

## Dataset
Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). Toward generating a new intrusion detection dataset and intrusion traffic characterization. ICISSP 2018. https://www.unb.ca/cic/datasets/ids-2017.html

`archive/` holds an earlier phishing-URL version of the project, not part of this submission.

## AI disclosure
Generative AI (Claude, Anthropic) was used to help draft code and text; all results come from the authors' own runs.
