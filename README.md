# Analisis Statistika Gempa Bumi di Indonesia

Repository ini berisi dataset dan hasil analisis statistika terhadap data kejadian gempa bumi di Indonesia menggunakan **Distribusi Poisson**. Analisis dilakukan untuk mengetahui pola frekuensi kejadian gempa bumi berdasarkan data yang telah diseleksi.

## 1. Dataset

Dataset yang digunakan bersumber dari Kaggle:

- **Nama dataset:** Earthquakes in Indonesia
- **Sumber:** [Kaggle – Earthquakes in Indonesia](https://www.kaggle.com/datasets/kekavigi/earthquakes-in-indonesia)
- **Periode data yang dianalisis:** 9 September 2022 – 26 Januari 2023
- **Jumlah data:** 200 baris data lengkap.

**Sheet Excel yang digunakan:**
- `data_manual` – Data yang digunakan untuk perhitungan dan analisis secara manual.
- `data_gempa` – Data kejadian gempa bumi yang digunakan dalam pengolahan dan analisis.

## 2. Metode Analisis

Metode yang digunakan adalah Distribusi Poisson untuk menganalisis frekuensi kejadian gempa bumi dalam interval waktu tertentu.

Tahapan analisis meliputi:
1. Pengumpulan dan seleksi dataset.
2. Pengolahan data kejadian gempa bumi.
3. Perhitungan rata-rata kejadian gempa bumi (λ).
4. Perhitungan varians dan standar deviasi.
5. Perhitungan peluang menggunakan Probability Mass Function (PMF).
6. Perhitungan peluang kumulatif menggunakan Cumulative Distribution Function (CDF).
7. Interpretasi hasil analisis.

## 3. Struktur Repository

```text
Statistika-Gempa/
├── README.md
├── dataset/
│   ├── dataset_asli.xlsx
│   └── dataset_200_baris.xlsx
└── hasil-analisis/
    └── analisis_statistika.xlsx
```

## 4. Tools yang Digunakan

- Microsoft Excel – Pengolahan dataset dan perhitungan statistika.
- Kaggle – Sumber dataset penelitian.

## 5. Hasil Analisis

Hasil analisis digunakan untuk mengetahui karakteristik frekuensi kejadian gempa bumi serta mengevaluasi kesesuaian data terhadap Distribusi Poisson melalui perbandingan nilai rata-rata dan varians.

Perhitungan lengkap dan hasil analisis dapat dilihat pada folder `hasil-analisis`.

## 6. Tujuan Repository

Repository ini dibuat sebagai dokumentasi tugas proyek mata kuliah Statistika yang berisi dataset, proses pengolahan, dan hasil analisis distribusi Poisson terhadap kejadian gempa bumi di Indonesia.
