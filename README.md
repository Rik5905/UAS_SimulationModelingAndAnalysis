# UAS Simulation Modelling And Analysis (DSD09)

## Optimization Pipeline for Bank Marketing Classification

### Anggota Kelompok

| NIM      | Nama                         |
| -------- | ---------------------------- |
| 36230024 | Ignatius Valensio Arwalembun |
| 36230037 | Vinsensius Erik Kie          |

### Dosen Pengampu

Bakhtiar Amaludin, S.Akun., M.Data.Sci

---

## Deskripsi Proyek

Proyek ini merupakan implementasi **Optimization Pipeline Machine Learning** menggunakan **Bank Marketing Dataset** untuk memprediksi kemungkinan seorang nasabah berlangganan produk **term deposit**.

Tahapan yang dilakukan meliputi:

* Data Understanding
* Exploratory Data Analysis (EDA)
* Data Preprocessing
* Feature Selection

  * Mutual Information
  * Random Forest Feature Importance
* Principal Component Analysis (PCA)
* Handling Imbalanced Data (SMOTE)
* Baseline Modeling

  * Logistic Regression
  * Random Forest
* Hyperparameter Tuning (Grid Search)
* Stratified K-Fold Cross Validation
* Evaluasi dan Analisis Hasil

---

## Dataset

**Dataset:** Bank Marketing Dataset

**Sumber:** UCI Machine Learning Repository

**Jumlah Data:** 45.211 records

**Target:** `y`

* `yes` → Nasabah berlangganan term deposit
* `no` → Nasabah tidak berlangganan term deposit

---

## Struktur Repository

```text
.
├── Bank_Marketing_Optimization_Pipeline.ipynb
├── bank-full.csv
└── README.md
```

---

## Hasil Utama

* Random Forest Feature Importance berhasil mereduksi fitur dari 51 menjadi 8 fitur.
* PCA mereduksi dimensi menjadi 7 komponen utama namun tidak meningkatkan performa model secara signifikan.
* SMOTE berhasil mengatasi permasalahan class imbalance.
* Random Forest memberikan performa lebih baik dibandingkan Logistic Regression.
* Hyperparameter Tuning menggunakan Grid Search menghasilkan peningkatan performa dibandingkan model baseline.
* Stratified K-Fold Cross Validation menunjukkan model yang stabil dan memiliki kemampuan generalisasi yang baik.

---

## Repository

Source code dan notebook proyek tersedia pada repository ini.
