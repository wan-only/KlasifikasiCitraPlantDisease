# Klasifikasi Citra Penyakit Tanaman Menggunakan Metode Random Forest

Proyek ini menggunakan algoritma **Random Forest** untuk mengklasifikasikan
citra penyakit tanaman ke dalam 38 kelas berdasarkan ekstraksi fitur warna
(RGB & HSV) dan tekstur (GLCM).

***

## Dataset

- **Nama Dataset:** Plant Disease Dataset
- **Link Dataset:** [Plant Disease](https://drive.google.com/drive/folders/17ptgegBPD5ziaoYYwCJbyoVI20OCrdfY?usp=sharing)
- **Jumlah Kelas:** 38 (berbagai penyakit tanaman dan kondisi sehat)
- **Sumber Data:** Google Drive (Google Colab)
- **Format Gambar:** `.jpg`, `.jpeg`, `.png`
- **Struktur Folder:**

```
PlantDisease/
├── train/
│   ├── Apple__Apple_scab/
│   ├── Apple__Black_rot/
│   ├── Apple__Cedar_apple_rust/
│   ├── Apple__healthy/
│   ├── Blueberry__healthy/
│   ├── Cherry_(including_sour)__healthy/
│   ├── Cherry_(including_sour)__Powdery_mildew/
│   ├── Corn_(maize)__Cercospora_leaf_spot Gray_leaf_spot/
│   ├── Corn_(maize)__Common_rust_/
│   ├── Corn_(maize)__healthy/
│   ├── Corn_(maize)__Northern_Leaf_Blight/
│   ├── Grape__Black_rot/
│   ├── Grape__Esca_(Black_Measles)/
│   ├── Grape__healthy/
│   ├── Grape__Leaf_blight_(Isariopsis_Leaf_Spot)/
│   ├── Orange__Haunglongbing_(Citrus_greening)/
│   └── ... (kelas lainnya)
└── valid/
    └── ... (struktur sama seperti train)
```

***

## Metode yang Digunakan

- **Ekstraksi Fitur (17 fitur per gambar):**
  - **Fitur Warna RGB (6 fitur):**
    Mean R, Std R, Mean G, Std G, Mean B, Std B
  - **Fitur Warna HSV (6 fitur):**
    Mean H, Std H, Mean S, Std S, Mean V, Std V
  - **Fitur Tekstur GLCM (5 fitur):**
    Contrast, Correlation, Energy, Homogeneity, Dissimilarity

- **Preprocessing:**
  - Resize ke 128×128 piksel
  - Konversi ke grayscale (untuk fitur tekstur GLCM)
  - Konversi ke HSV (untuk fitur warna HSV)
  - Normalisasi fitur dengan `StandardScaler`
  - Encoding label dengan `LabelEncoder`

- **Algoritma:**
  **Random Forest** dengan `n_estimators=200`, `n_jobs=-1`

- **Evaluasi:**
  Accuracy, Precision, Recall, F1-Score, Confusion Matrix, Feature Importance

***

## Pembagian Data

| Split      | Sumber Folder | Keterangan                          |
|------------|---------------|-------------------------------------|
| Training   | `train/`      | Data latih untuk membangun model    |
| Validation | `valid/`      | Data uji untuk evaluasi performa    |

Struktur folder telah dipisahkan langsung oleh dataset (bukan split otomatis),
sehingga pembagian mengikuti folder `train/` dan `valid/` yang tersedia.

***

## Struktur Kode

```
2318013IrzaKurniawanKlasifikasiCitraPlantMetodeRandomForest.ipynb
├── Step 1  - Mount Drive & Verifikasi
├── Step 2  - Import Library
├── Step 3  - Fungsi Ekstraksi Fitur
├── Step 4  - Konfigurasi Sampling
├── Step 5  - Ekstraksi Fitur Train
├── Step 6  - Ekstraksi Fitur Valid
├── Step 7  - Simpan CSV
├── Step 8  - Encoding & Split X/y
├── Step 9  - Visualisasi Distribusi Kelas
├── Step 10 - Training Random Forest
├── Step 11 - Evaluasi Model
├── Step 12 - Confusion Matrix
├── Step 13 - Feature Importance
├── Step 14 - Simpan Model
└── Step 15 - Fungsi Prediksi Citra Baru
```

***

## Catatan

- Notebook ini dirancang untuk berjalan di **Google Colab** dengan dataset yang
  diakses melalui **Google Drive**.
- Waktu ekstraksi fitur bergantung pada jumlah data dan `MAX_SAMPLES_PER_CLASS`
  yang dipilih.
- Untuk hasil terbaik, gunakan `MAX_SAMPLES_PER_CLASS = None` dengan runtime
  yang memiliki RAM memadai (≥ 12 GB).

***

