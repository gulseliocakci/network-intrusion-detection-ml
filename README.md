# Network Intrusion Detection Using Ensemble Machine Learning Algorithms

> **🌍 This README is available in both English and Turkish.**
> **🌍 Bu README dosyası hem İngilizce hem de Türkçe olarak hazırlanmıştır.**

---

# 🇬🇧 English

## Overview

This project presents a machine learning-based network intrusion detection system using the **CICIDS2017** dataset. The primary objective is to compare the performance of different ensemble learning algorithms for detecting various types of cyber attacks.

The project follows a complete machine learning workflow, including:

* Exploratory Data Analysis (EDA)
* Data preprocessing
* Model training
* Model evaluation
* Performance comparison
* Results reporting

---

## Project Structure

```
CICIDS2017_Project
│
├── data/
│   ├── Original CICIDS2017 CSV files
│   └── cicids2017_sampled.csv
│
├── processed/
│   ├── X_train.csv
│   ├── X_test.csv
│   ├── y_train.csv
│   ├── y_test.csv
│   └── model_results.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Preprocessing.ipynb
│   ├── 03_Modeling.ipynb
│   └── 04_Results_Report.ipynb
│
├── README.md
└── requirements.txt
```

---

## Dataset

The project uses the **CICIDS2017** dataset containing normal network traffic and multiple cyber attack types.

To reduce memory usage during development, a **20% stratified sample** of the original dataset was created while preserving the original class distribution.

---

## Machine Learning Models

The following ensemble learning algorithms were evaluated:

* Random Forest
* Extra Trees
* AdaBoost
* Gradient Boosting*
* XGBoost
* LightGBM
* CatBoost
* Voting Classifier

> *Gradient Boosting could not be fully evaluated because of the large dataset size and long training time.*

---

## Performance Summary

| Algorithm         |   Accuracy |
| ----------------- | ---------: |
| XGBoost           | **0.9983** |
| Voting Classifier |     0.9983 |
| Random Forest     |     0.9982 |
| Extra Trees       |     0.9978 |
| CatBoost          |     0.9976 |
| AdaBoost          |     0.9155 |
| LightGBM          |     0.7886 |

---

## Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* XGBoost
* LightGBM
* CatBoost
* Jupyter Notebook

---

## Running the Project

Run the notebooks in the following order:

1. 01_EDA.ipynb
2. 02_Preprocessing.ipynb
3. 03_Modeling.ipynb
4. 04_Results_Report.ipynb

---

## Results

Among the evaluated models, **XGBoost** achieved the highest overall performance, closely followed by the **Voting Classifier**, **Random Forest**, and **Extra Trees**. The results demonstrate that ensemble learning methods are highly effective for network intrusion detection on the CICIDS2017 dataset.

---

# 🇹🇷 Türkçe

## Proje Hakkında

Bu proje, **CICIDS2017** veri seti kullanılarak geliştirilen makine öğrenmesi tabanlı bir ağ saldırı tespit sistemidir. Projenin temel amacı, farklı ensemble öğrenme algoritmalarının siber saldırıları tespit etme performanslarını karşılaştırmaktır.

Proje aşağıdaki aşamalardan oluşmaktadır:

* Keşifsel Veri Analizi (EDA)
* Veri ön işleme
* Model eğitimi
* Model değerlendirmesi
* Algoritma karşılaştırması
* Sonuçların raporlanması

---

## Klasör Yapısı

```
CICIDS2017_Project
│
├── data/
├── processed/
├── notebooks/
├── README.md
└── requirements.txt
```

---

## Veri Seti

Projede normal ağ trafiği ve farklı saldırı türlerini içeren **CICIDS2017** veri seti kullanılmıştır.

Bellek kullanımını azaltmak amacıyla sınıf dağılımı korunarak veri setinin **%20'lik stratified örneklemi** oluşturulmuştur.

---

## Kullanılan Algoritmalar

* Random Forest
* Extra Trees
* AdaBoost
* Gradient Boosting
* XGBoost
* LightGBM
* CatBoost
* Voting Classifier

---

## Performans Özeti

| Algoritma         |   Accuracy |
| ----------------- | ---------: |
| XGBoost           | **0.9983** |
| Voting Classifier |     0.9983 |
| Random Forest     |     0.9982 |
| Extra Trees       |     0.9978 |
| CatBoost          |     0.9976 |
| AdaBoost          |     0.9155 |
| LightGBM          |     0.7886 |

---

## Kullanılan Teknolojiler

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* XGBoost
* LightGBM
* CatBoost
* Jupyter Notebook

---

## Çalıştırma Sırası

Notebook dosyalarını aşağıdaki sırayla çalıştırınız:

1. 01_EDA.ipynb
2. 02_Preprocessing.ipynb
3. 03_Modeling.ipynb
4. 04_Results_Report.ipynb

---

## Sonuç

Yapılan deneyler sonucunda **XGBoost** en yüksek performansı göstermiştir. Voting Classifier, Random Forest ve Extra Trees algoritmaları da oldukça başarılı sonuçlar üretmiştir. Elde edilen bulgular, ensemble öğrenme yöntemlerinin ağ saldırılarının tespitinde etkili çözümler sunduğunu göstermektedir.

---

## License / Lisans

This project was developed for educational and research purposes.

Bu proje eğitim ve araştırma amaçlı geliştirilmiştir.
