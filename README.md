# BNPL Risk Intelligence: Dashboard Analisis dan Prediksi Risiko Pembayaran BNPL

Dashboard berbasis **Gradio** untuk menganalisis portofolio *Buy Now Pay Later* (BNPL) dan memprediksi risiko pembayaran calon pengguna menggunakan algoritma **Random Forest**.

Proyek ini disusun untuk Ujian Akhir Semester mata kuliah **Lab Teknologi Keuangan**, Program Studi Bisnis Digital, Fakultas Ekonomika dan Bisnis, Universitas Diponegoro.

> Hasil prediksi dalam proyek ini hanya untuk pembelajaran dan simulasi akademik, tidak untuk keputusan kredit sungguhan.

Demo: https://300752d5a91f9be535.gradio.live/ (tautan Gradio sementara, berlaku paling lama satu minggu)

## Fitur Dashboard

| Tab | Isi |
| --- | --- |
| Executive Overview | Kartu KPI portofolio dan tabel rata-rata profil pengguna per status pembayaran |
| Real-Time Risk Prediction | Input profil calon pengguna (slider dan dropdown), lalu menampilkan kelas risiko, probabilitas, interpretasi, dan rekomendasi |
| Model Diagnostics | Accuracy, macro F1-score, confusion matrix, dan feature importance |

## Dataset

Dataset yang digunakan adalah [Buy Now, Pay Later (BNPL) Dataset](https://www.kaggle.com/datasets/bhanageviraj/buy-now-pay-later-bnpl-dataset) dari Kaggle (diunggah oleh bhanageviraj). Pembuat dataset menyebutnya sebagai data sintetis.

- 50.000 transaksi, 9 kolom
- Target: `Repayment_Status` dengan tiga kelas, yaitu Paid On Time (75,22%), Late Payment (16,02%), dan Defaulted (8,76%)
- Fitur model: `Annual_Income`, `Credit_Score`, `Purchase_Amount`, `Gender`, `Purchase_Category`, `BNPL_Provider`

## Struktur Repository

```
├── README.md
├── BNPL_Dashboard_(UAS_Fintech).ipynb   # seluruh kode: data, model, dan dashboard
└── screenshots/                         # tampilan dashboard
```

## Cara Menjalankan

1. Buka `BNPL_Dashboard_(UAS_Fintech).ipynb` di [Google Colab](https://colab.research.google.com/).
2. Unduh `bnpl_dataset.csv` dari [Kaggle](https://www.kaggle.com/datasets/bhanageviraj/buy-now-pay-later-bnpl-dataset), lalu unggah ke panel **Files** sehingga berada di `/content/bnpl_dataset.csv`.
3. Pilih **Runtime → Run all**. Sel pertama akan memasang Gradio (`pip install -q gradio`).
4. Tunggu proses *hyperparameter tuning* (CELL 8) selesai.
5. Pada CELL 14, buka tautan yang muncul setelah tulisan `Running on public URL`.

Tautan `gradio.live` berlaku paling lama satu minggu dan berhenti saat sesi Colab berakhir, sehingga notebook perlu dijalankan ulang untuk mendapatkan tautan baru.

## Metode

1. Pemeriksaan data: tidak ada nilai kosong maupun duplikat.
2. Penanganan *outlier* dengan *IQR capping* pada `Purchase_Amount`.
3. Pembagian data latih dan uji 80:20 secara *stratified*.
4. Pipeline `OneHotEncoder` + `RandomForestClassifier(class_weight='balanced')`.
5. *Hyperparameter tuning* dengan `RandomizedSearchCV` dan `StratifiedKFold` 3 lipatan, kriteria `f1_macro`.

Parameter terbaik: `n_estimators=300`, `max_depth=20`, `min_samples_split=5`, `min_samples_leaf=4`.

## Hasil Model (10.000 data uji)

| Metrik | Nilai |
| --- | --- |
| Accuracy | 65,77% |
| Macro F1-score | 42,83% |
| Recall kelas Defaulted | 0,29 |
| Baseline kelas mayoritas (accuracy / macro F1) | 75,22% / 28,62% |

*Credit score*, pendapatan tahunan, dan nilai pembelian adalah fitur dengan *feature importance* tertinggi. Kemampuan model membedakan kelas risiko masih terbatas, sehingga model hanya cocok sebagai alat penyaring awal.

## Tampilan Dashboard

**Executive Overview**

![Executive Overview](screenshots/01_executive_overview_kpi.jpg)
![Tabel profil per status](screenshots/02_executive_overview_tabel.jpg)

**Real-Time Risk Prediction**

![Prediksi profil median](screenshots/03_prediksi_profil_median.jpg)
![Preset risiko rendah](screenshots/04_prediksi_risiko_rendah.jpg)
![Preset risiko tinggi](screenshots/05_prediksi_risiko_tinggi.jpg)

**Model Diagnostics**

![Model Diagnostics](screenshots/06_model_diagnostics.jpg)

## Keterbatasan

- Data bersifat sintetis dan tidak memuat periode transaksi.
- KPI "Kasus Gagal Bayar" di dashboard masih menggabungkan status Late Payment dan Defaulted.
- Dashboard belum memiliki autentikasi, basis data, atau koneksi data *real-time*.

## Teknologi

Python, Google Colab, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, joblib, Pillow, Gradio

## Penyusun

**Raida Muna** (NIM 12010223140012)
Program Studi Bisnis Digital, Fakultas Ekonomika dan Bisnis, Universitas Diponegoro, 2026

Dosen pengampu:
- Foza Hadyu Hasanatina, S.E., M.Sc.
- Irma Tsuraya Choirinnida, M.B.A.
- Danes Quirira Octavio, S.E., M.Sc.
