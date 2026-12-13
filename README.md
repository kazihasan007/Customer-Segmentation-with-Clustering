# 🛒 Customer Segmentation with K-Means & Hierarchical Clustering

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)

> **How can a retailer group its customers by behaviour so that marketing spend goes where it pays off?**

## TL;DR
- Turned **950,000+ e-commerce transactions (2012–2016)** into customer-level features: **Frequency, Recency, Customer Lifetime Value, Average Unit Cost and Age**.
- **Elbow + Silhouette** analysis both pointed to **k = 4**. K-means segments were cross-checked with **hierarchical clustering** and visualised with **PCA and t-SNE**.
- Each of the four segments comes with a **specific marketing action**.

## Approach
1. **Cleaning:** removed duplicates and parsed currency strings and negative values.
2. **Feature engineering:** aggregated transactions to one row per customer (unique orders, days since last order, total profit, mean unit cost, age).
3. **Scaling:** standardised all features.
4. **Model selection:** inertia (elbow) and silhouette score for k = 2–10.
5. **Clustering:** K-means (k = 4), checked against a hierarchical-clustering dendrogram.
6. **Interpretation:** per-cluster boxplots, PCA / t-SNE projections.

## Segments & actions

| Segment | Profile | Recommended action |
|---|---|---|
| 💎 **Core Loyal** | Highest frequency and CLV, recent purchases | Loyalty programme, VIP previews, keep them |
| ⚠️ **At-Risk / Dormant** | Lowest frequency, longest since last order, low CLV | Win-back emails, targeted discounts, satisfaction surveys |
| 🛍️ **High-Value Occasional** | Infrequent but high unit spend and CLV, slightly younger | Premium lines, cross-sell, limited-time offers |
| 🌱 **Newcomers** | Younger, low spend, early in their lifecycle | Onboarding journeys and nudges toward a second purchase |

## Repository contents
| File | Description |
|---|---|
| `Hoque_Hoque_CAM_C101_Week_6_Mini-project.ipynb` | Full analysis notebook |
| `Hoque_Kazi_CAM_C101_Week_6_Mini-project-1.pdf` | Written report |

**Data:** SAS (2024), *E-commerce Dataset for Marketing Segmentation*.

---
*Part of the Cambridge Data Science Career Accelerator. See my [profile](https://github.com/kazihasan007) for more projects.*
