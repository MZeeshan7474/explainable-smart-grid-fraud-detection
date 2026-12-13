# Explainable fraud detection in smart grids using enhanced deep learning approach

[![Publication](https://img.shields.io/badge/Springer%20Nature-Published%20Research-176b87)](https://doi.org/10.1007/s41870-025-03083-x) ![HTML](https://img.shields.io/badge/HTML-Interactive%20Demonstration-087F8C) ![XAI](https://img.shields.io/badge/Deep%20Learning-Explainable%20AI-5965ae)

## Research overview

An interactive research demonstration accompanying the published study in *International Journal of Information Technology*. Explore electricity theft screening, temporal consumption patterns, graph-based relationships, class imbalance and interpretable decisions in a synthetic smart grid.

<p align="center">
  <a href="https://mzeeshan7474.github.io/explainable-smart-grid-fraud-detection/">
    <img src="assets/simulation-preview.svg" alt="Smart Grid Intelligence Lab dashboard illustration" width="100%">
  </a>
</p>
<p align="center">
  <a href="https://mzeeshan7474.github.io/explainable-smart-grid-fraud-detection/">
    <img src="https://img.shields.io/badge/%E2%96%B6%20Open%20the%20full%20interactive%20HTML%20simulation-087F8C?style=for-the-badge" alt="Open the full interactive HTML simulation">
  </a>
</p>


**Offline access:** If GitHub Pages is unavailable, [Download the standalone HTML](https://github.com/MZeeshan7474/explainable-smart-grid-fraud-detection/blob/main/index.html), use the download icon on the file page, and open the saved file in your browser. No installation is required.

## Interactive simulation

- **Smart grid network:** Explore 24 synthetic consumer accounts across four distribution zones.
- **Scenario laboratory:** Switch between ordinary consumption, anomalous consumption and legitimate demand changes.
- **Consumption monitoring:** Replay a 60-day timeline and inspect individual account readings.
- **Risk screening:** Adjust the review threshold and observe changes in flagged accounts, confusion matrix, precision and recall.
- **Explainable screening:** Inspect additive temporal and peer-deviation contributions to the illustrative score.
- **Class balancing:** Explore the effect of illustrative minority oversampling.
- **Research architecture:** Inspect the stages of the published TCN–GCN–SHAP framework.
- **MARS metrics:** Compare selected published individual and paired classifier results.

The standalone HTML runs entirely in a browser. Synthetic scenarios use an independent illustrative scoring formula, not trained TCN–GCN inference or computed SHAP values. A review flag is not proof of theft.

## Research methodology

The published framework uses electricity consumption records from the State Grid Corporation of China (SGCC). Missing values are handled through interpolation, followed by min–max normalization and SMOTE for class imbalance. TCN extracts temporal representations, GCN performs classification, and SHAP provides post-hoc interpretation. MARS metrics evaluate complementary detection performance.

| Dataset characteristic | Published count |
|---|---:|
| Consumer accounts | 42,372 |
| Honest accounts | 38,757 |
| Fraudulent accounts | 3,615 |
| Daily observations per account | 1,035 |

## Published research results

| Metric | Reported result |
|---|---:|
| Accuracy | 95.70% |
| F1-score | 95.90% |
| AUC | 98.51% |

### Selected MARS results

| Classifier | ShineThrough |
|---|---:|
| GCN | 0.52 |
| LR | 0.01 |
| SVM | 0.00 |
| GCN + GRU | 0.66 |
| GCN + LR | 0.55 |
| GCN + LSTM | 0.52 |

| Classifier | Occlusion |
|---|---:|
| GCN | 0.05 |
| LR | 0.68 |
| LSTM | 0.89 |
| GCN + LR | 0.02 |
| GCN + SVM | 0.02 |
| GCN + GRU | 0.03 |
| GCN + LSTM | 0.05 |

Higher ShineThrough and lower Occlusion are preferable. These reported findings are separate from the synthetic scenario outputs.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | Interactive Smart Grid Intelligence Lab |
| `assets/simulation-preview.svg` | Original dashboard preview illustration |
| `published_results.csv` | Selected numerical findings from the article |
| `CITATION.cff` | Official article citation metadata |

Open `index.html` locally or launch the GitHub Pages simulation.

## Cite this article

Younas, M.Z., Malik, M.S.I. Explainable fraud detection in smart grids using enhanced deep learning approach. *Int. j. inf. tecnol.* (2026).

**Paper link (DOI):** [https://doi.org/10.1007/s41870-025-03083-x](https://doi.org/10.1007/s41870-025-03083-x)

Published January 12, 2026.

This independent demonstration uses original code, graphics and synthetic data. The publisher's article, figures and underlying consumer records are not redistributed. Article access and reuse are governed by the publisher's terms.
