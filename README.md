# 💳 Credit Card Customer Segmentation

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

Unsupervised segmentation of ~9,000 credit-card holders based on 6 months of spending, payment and cash-advance behavior, with a marketing action for each segment.

**Topics:** clustering · K-Means · PCA · customer segmentation

> 🇹🇷 Türkçe açıklama için [aşağıya bakın](#-türkçe).

## 📊 Results

| Segment | Share | Profile | Action |
|---|---|---|---|
| **Premium big spenders** | 29% | Highest purchases, frequent buyers, high limits | Premium card, rewards, limit increases |
| **Installment shoppers** | 23% | Frequent installment purchases, low balance | 0% installment campaigns with partners |
| **Cash-advance revolvers** | 31% | Card used as cash source, ~65% utilization | Cheaper personal-loan / balance-transfer offer, risk monitoring |
| **Low-activity users** | 18% | Rare, small purchases | Re-activation cashback |

## ✨ Highlights

- `log1p` transform before scaling so a few extreme spenders don't dominate the distances.
- k chosen with **elbow, silhouette and Davies-Bouldin** (k = 4, silhouette ≈ 0.22).
- Rule-based segment naming from cluster profiles + standardized-center heatmap and PCA view.
- Key insight: almost a third of customers mainly use **cash advances**.

<p align="center"><img src="figures/04_segment_heatmap.png" width="850" alt="Segment profiles"><br><em>Segment profiles</em></p>

<p align="center"><img src="figures/05_pca_segments.png" width="850" alt="Segments in PCA space"><br><em>Segments in PCA space</em></p>

## 🔍 Approach

EDA (skew, correlations) → median imputation, log transform, StandardScaler → K-Means for k = 2…10 with elbow / silhouette / Davies-Bouldin → K-Means (k = 4) → segment profiles, heatmap, PCA projection → marketing recommendations.

The notebook is organized in five sections: **1. Data loading & EDA → 2. Preprocessing → 3. Modeling → 4. Evaluation → 5. Conclusions & recommendations**, with every step explained in English and Turkish.

## 📁 Project structure

```
credit-card-customer-segmentation/
├── credit_card_customer_segmentation.ipynb       # full analysis (executed, with outputs)
├── data/CC_GENERAL.csv                           # dataset
├── figures/                                      # charts exported by the notebook
├── requirements.txt
└── LICENSE
```

## 🚀 How to run

```bash
git clone https://github.com/Efxyz/credit-card-customer-segmentation.git
cd credit-card-customer-segmentation
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook credit_card_customer_segmentation.ipynb
```

## 📦 Dataset

Credit Card Dataset for Clustering — 8,950 customers × 18 columns. Source: [Kaggle](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata). The data belongs to its original authors and is included here for reproducibility.

---

## 🇹🇷 Türkçe

### Credit Card Customer Segmentation

~9.000 kredi kartı müşterisinin harcama, ödeme ve nakit avans davranışına göre K-Means ile segmentasyonu.
- Çarpık parasal değişkenlere log dönüşümü ve ölçekleme uygulandı; küme sayısı dirsek, Silhouette ve Davies-Bouldin ile seçildi (k = 4).
- Segmentler: **Premium yüksek harcayanlar (%29)**, **Taksitli alışveriş yapanlar (%23)**, **Nakit avans kullanıcıları (%31)**, **Düşük aktiviteliler (%18)**.
- Her segment için pazarlama önerisi; müşterilerin yaklaşık üçte biri kartı ağırlıklı olarak nakit avans için kullanıyor.

**Çalıştırmak için:** `pip install -r requirements.txt` ardından `jupyter notebook credit_card_customer_segmentation.ipynb`.

---

👤 **Efe Işık** · [GitHub @Efxyz](https://github.com/Efxyz)
