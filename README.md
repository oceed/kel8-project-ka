# Project Team Based — Klasifikasi Jenis Ikan (Decision Tree & KNN dari Nol)

**Mata Kuliah:** CAK3DAB3 - Kecerdasan Artifisial (S1 Informatika PJJ 2025/2026 Semester Ganjil)  
**Kelompok:** Kelompok 8  
**Dataset:** [Fishes_Data_01.xlsx (Zenodo DOI: 10.5281/zenodo.15672703)](https://doi.org/10.5281/zenodo.15672703) — sheet `Single_fish` diekspor utuh tanpa perubahan ke `Single_fish_raw.csv`.

## Jalankan Langsung di Google Colab

Klik salah satu tautan di bawah lalu pilih **Runtime → Run all** (dataset akan otomatis terunduh dari repository ini):

1. **Notebook Utama — Implementasi Manual dari Nol (Tanpa Library ML):**  
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/oceed/kel8-project-ka/blob/main/Klasifikasi_Ikan_Decision_Tree_KNN_Manual.ipynb)
2. **Notebook Lampiran — Manual + Pembanding Scikit-learn & Visualisasi:**  
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/oceed/kel8-project-ka/blob/main/Klasifikasi_Ikan_Decision_Tree_KNN_Manual_dan_Library.ipynb)

## Struktur Repository

- `Klasifikasi_Ikan_Decision_Tree_KNN_Manual.ipynb` — Implementasi penuh Decision Tree, KNN, Z-score scaling, Stratified Split, 5-Fold Cross-Validation, Grid Search, dan metrik evaluasi menggunakan Python standard library saja.
- `Klasifikasi_Ikan_Decision_Tree_KNN_Manual_dan_Library.ipynb` — Notebook yang sama ditambah lampiran pembanding Scikit-learn dan visualisasi Matplotlib untuk laporan & presentasi.
- `Single_fish_raw.csv` — Salinan mentah (100% identik) dari sheet `Single_fish` pada `Fishes_Data_01.xlsx`.
- `figures/` — Grafik hasil EDA, perbandingan metrik, confusion matrix, dan struktur Decision Tree untuk laporan dan slide presentasi.

## Ringkasan Hasil Uji (46 Sampel Test Set)

| Model | Hyperparameter Terbaik | 5-Fold CV Accuracy | Test Accuracy | Macro Precision | Macro Recall | Macro F1 |
|---|---|---:|---:|---:|---:|---:|
| **Decision Tree (Manual)** | `criterion='entropy'`, `max_depth=3` | **87.97%** | **84.78%** | 79.02% | **83.77%** | **80.78%** |
| **KNN (Manual)** | `metric='euclidean'`, `k=7` | 85.75% | **84.78%** | **79.44%** | 77.53% | 78.40% |
