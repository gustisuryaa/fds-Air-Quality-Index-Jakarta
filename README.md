# Klasifikasi Kategori Kualitas Udara (ISPU) DKI Jakarta

Tugas Proyek **Model Klasifikasi dengan Supervised Learning**, mata kuliah Fundamental Data Science, Universitas Islam Indonesia.

## Deskripsi

Membangun dan membandingkan dua model klasifikasi (Logistic Regression dan Random Forest) untuk memprediksi kategori Indeks Standar Pencemar Udara (ISPU) harian di DKI Jakarta dari konsentrasi polutan, stasiun pemantau, dan bulan.

## Dataset

| Komponen | Keterangan |
|---|---|
| Nama | Air Quality Index in Jakarta (`ispu_dki_all.csv`) |
| Sumber | [Kaggle](https://www.kaggle.com/datasets/senadu34/air-quality-index-in-jakarta-2010-2021), data asli dari Satu Data Jakarta |
| Cakupan | Harian, Januari 2010 sampai Februari 2025, 5 stasiun pemantau |
| Jumlah baris | 5.538 (data mentah) |
| Jumlah fitur | 11 kolom mentah (10 fitur kandidat dan 1 target) |
| Target | `categori` (6 kelas) |

## Isi Repository

| Berkas | Keterangan |
|---|---|
| `Air_Quality_Index_Jakarta.ipynb` | Notebook utama: collecting data, cleaning/pre-processing, EDA, modeling, evaluation |
| `README.md` | Dokumen ini |

## Cara Menjalankan

1. Buka notebook di Google Colab (tombol **Open in Colab** di bagian atas notebook).
2. Isi variabel `NIM_KETUA` dengan NIM ketua kelompok (dipakai sebagai `random_state`).
3. Jalankan semua sel lewat **Runtime → Run all**. Dataset diunduh otomatis dengan `kagglehub`.

## Anggota Kelompok

| No | Nama | NIM | Peran |
|---|---|---|---|
| 1 | [ISI] | [ISI] | Ketua |
| 2 | [ISI] | [ISI] | Anggota |
| 3 | [ISI] | [ISI] | Anggota |
| 4 | [ISI] | [ISI] | Anggota |
