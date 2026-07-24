# Network Intrusion Detection using Machine Learning

> 🇹🇷 Türkçe açıklama aşağıdadır.
> 🇬🇧 English description is provided first.

---

# 🇬🇧 English

## Overview

This project implements a Machine Learning based Network Intrusion Detection System (NIDS) using the CICIDS2017 dataset.

The project includes the complete workflow from data exploration and preprocessing to model training, evaluation, and comparison of multiple machine learning algorithms.

---

## Dataset

Dataset used:

- CICIDS2017

Since the dataset is very large, it is **not included** in this repository.

Please download the original dataset and place the CSV files inside the `data/` directory before running the notebooks.

---

## Project Structure

```
network-intrusion-detection-ml/
│
├── data/
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Preprocessing.ipynb
│   ├── 03_Models.ipynb
│   └── 04_Results_Report.ipynb
│
├── processed/
│   └── model_results.csv
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Workflow

1. Exploratory Data Analysis (EDA)
2. Data Cleaning & Preprocessing
3. Feature Encoding
4. Model Training
5. Model Evaluation
6. Performance Comparison

---

## Machine Learning Models

- Random Forest
- Extra Trees
- AdaBoost
- Gradient Boosting
- XGBoost
- LightGBM
- CatBoost
- Voting Classifier

---

## Model Performance

| Model | Accuracy |
|--------|----------|
| Random Forest | 99.83% |
| Extra Trees | 99.78% |
| AdaBoost | 91.55% |
| Gradient Boosting | Not Completed |
| XGBoost | 99.83% |
| LightGBM | 78.86% |
| CatBoost | 99.76% |
| Voting Classifier | 99.83% |

---

## Requirements

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the notebooks in the following order:

1. 01_EDA.ipynb
2. 02_Preprocessing.ipynb
3. 03_Models.ipynb
4. 04_Results_Report.ipynb

---

# 🇹🇷 Türkçe

## Proje Hakkında

Bu proje, CICIDS2017 veri seti kullanılarak geliştirilmiş Makine Öğrenmesi tabanlı bir Ağ Saldırı Tespit Sistemi (Network Intrusion Detection System - NIDS) uygulamasıdır.

Projede veri analizi, ön işleme, model eğitimi, performans değerlendirmesi ve farklı makine öğrenmesi algoritmalarının karşılaştırılması gerçekleştirilmiştir.

---

## Kullanılan Veri Seti

- CICIDS2017

Veri seti büyük boyutlu olduğu için GitHub deposuna eklenmemiştir.

Notebookları çalıştırmadan önce orijinal CSV dosyalarını `data/` klasörüne eklemeniz gerekmektedir.

---

## Kullanılan Algoritmalar

- Random Forest
- Extra Trees
- AdaBoost
- Gradient Boosting
- XGBoost
- LightGBM
- CatBoost
- Voting Classifier

---

## Sonuçlar

En başarılı modeller:

- XGBoost
- Voting Classifier
- Random Forest

Bu modeller yaklaşık **%99.8 doğruluk (Accuracy)** elde etmiştir.

---

## Kurulum

```bash
pip install -r requirements.txt
```

Notebookları aşağıdaki sırayla çalıştırınız:

1. 01_EDA.ipynb
2. 02_Preprocessing.ipynb
3. 03_Models.ipynb
4. 04_Results_Report.ipynb