# Phishing URL Detection with Deep Learning

DLC — Deep Learning in Cybersecurity, Astana IT University (2026–2027)
Team: **Sanzhar Mustafin, Olzhas Daikenov**

Detecting phishing URLs with a PyTorch MLP (residual block), compared with Logistic Regression and Gradient Boosting on the **PhiUSIIL Phishing URL Dataset** (UCI id 967, 235,795 URLs).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YoungeS228/phishing-url-detection-dl/blob/main/notebooks/Assignment1_Phishing_URL_Mustafin.ipynb)

## Assignment 1 — what is inside
| Part | Content |
|---|---|
| A | EDA (NaN, ±Inf, duplicates, constant columns), feature leakage audit, group-aware 70/15/15 split by registered domain, train-only scaling |
| B | Logistic Regression and HistGradientBoosting, tuned on validation, timed |
| C | Custom PyTorch MLP (BatchNorm/LayerNorm, GELU, Dropout, residual blocks, cosine LR), weighted BCE, early stopping on PR-AUC, validation threshold (FPR ≤ 1 %) |
| D | 3-seed benchmark (mean ± std), regime shift (held-out TLDs + perturbed URLs), error analysis |

## How to run
Open the notebook in Google Colab with the badge above and click **Runtime → Run all**. The dataset is downloaded automatically from UCI. Results are saved to `results/`.

Locally:
```bash
pip install -r requirements.txt
jupyter notebook notebooks/Assignment1_Phishing_URL_Mustafin.ipynb
```

## Dataset
Prasad, A., & Chandra, S. (2024). PhiUSIIL: A diverse security profile empowered phishing URL detection framework based on similarity index and incremental learning. *Computers & Security*, 136, 103545. License: CC BY 4.0.

## AI disclosure
Generative AI (Claude, Anthropic) was used to help draft code and text; all results come from the author's own runs.

## Results (test set, mean of 3 seeds)
| Model | PR-AUC | Macro F1 | FPR |
|---|---|---|---|
| Logistic Regression | 0.9990 | 0.9976 | 0.05% |
| Gradient Boosting | 0.9984 | 0.9975 | 0.04% |
| MLP | 0.9984 | 0.9981 | 0.03% |
