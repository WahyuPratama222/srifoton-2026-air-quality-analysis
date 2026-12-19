<div align="center">
  <h1>🌤️ Air Quality Classification — Srifoton 2026</h1>

  <p>
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
    <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
    <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
    <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
    <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
    <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white" />
    <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white" />
    <img src="https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  </p>

  <p>
    <strong>Mini Challenge Workshop Srifoton 2026 — Klasifikasi Kualitas Udara</strong><br />
    <em>EDA → Data Cleaning → Preprocessing Manual → Random Forest &amp; KNN → Evaluasi</em>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Status-Completed-success?style=flat-square" />
    <img src="https://img.shields.io/badge/Version-1.0.0-blue?style=flat-square" />
    <img src="https://img.shields.io/badge/Author-Wahyu%20Pratama-informational?style=flat-square" />
  </p>
</div>

---

## 🌟 Overview

Proyek ini adalah **analisis end-to-end klasifikasi kualitas udara** berbasis notebook
Jupyter untuk Mini Challenge Workshop **Srifoton 2026**. Dataset berisi **719 baris**
pengukuran dari **8 kota besar di Indonesia** dengan **13 fitur** (jarak ke kawasan
industri, kepadatan penduduk, 6 indeks polutan, suhu, kelembapan, bulan, dan musim)
untuk memprediksi target multiclass `kategori_kualitas_udara`
(`Baik`, `Sedang`, `Tidak Sehat`, `Berbahaya`).

Alur pengerjaan mengikuti materi workshop: **Exploratory Data Analysis (EDA)** →
**Data Cleaning** → **Preprocessing manual (tanpa data leakage)** → **pemodelan
Random Forest dan KNN** → **evaluasi train vs test** dalam bentuk laporan riset mini.

---

## ✨ Sorotan Analisis

- 📊 **EDA lengkap** — distribusi target (bar & pie), histogram tiap polutan per kategori,
  distribusi kualitas udara per kota, boxplot outlier, dan heatmap korelasi fitur numerik.
- 🧹 **Data Cleaning** — imputasi missing value dengan **median**, penghapusan **10 data
  duplikat**, dan pembersihan outlier `suhu_celsius` serta `indeks_debu_halus` memakai
  filter persentil **5%–95%**.
- 🔒 **Preprocessing manual tanpa data leakage** — `LabelEncoder` target & musim,
  `OneHotEncoder` kota, dan `MinMaxScaler` numerik; seluruh transformer hanya di-`fit`
  pada data train lalu di-`transform` ke data test.
- 🌲 **Dua model dibandingkan** — **Random Forest** dan **K-Nearest Neighbors (KNN)**
  dengan parameter default dan `random_state=42`.
- 📈 **Evaluasi train vs test** — Accuracy, Precision, Recall, dan F1-Score (macro)
  untuk mendeteksi overfitting/underfitting.
- ✅ **Terstruktur sebagai laporan** — setiap tahap disertai pertanyaan pemandu dan
  jawaban dalam sel Markdown.

---

## 🛠️ Tech Stack

| Kategori            | Teknologi                          |
| ------------------- | ---------------------------------- |
| Bahasa              | Python 3.14                        |
| Environment         | Jupyter Notebook (`ipykernel`)     |
| Manipulasi Data     | pandas 3.0.5, NumPy 2.5.3          |
| Machine Learning    | scikit-learn 1.9.1                 |
| Visualisasi         | Matplotlib 3.11.2, Seaborn 0.13.2  |
| Pembacaan Dataset   | openpyxl 3.1.5 (Excel `.xlsx`)     |

---

## 📋 Daftar Isi

1. [Dataset](#-dataset)
2. [Alur Analisis](#-alur-analisis)
3. [Hasil](#-hasil)
4. [Project Structure](#-project-structure)
5. [Cara Menjalankan](#-cara-menjalankan)
6. [Catatan & Keterbatasan](#-catatan--keterbatasan)

---

## 📂 Dataset

File: **`Dataset_kualitasUdara_Srifoton_Workshop.xlsx`**

- **Ukuran:** 719 baris × 14 kolom (13 fitur + 1 target)
- **Kota:** Makassar (101), Bandung (96), Medan (95), Semarang (92),
  Yogyakarta (90), Jakarta (88), Palembang (81), Surabaya (76)
- **Musim:** Hujan (453), Kemarau (266)
- **Target `kategori_kualitas_udara`:** Berbahaya (180), Baik (180),
  Sedang (180), Tidak Sehat (179)
- **Kualitas data awal:** 30 missing value (`jarak_ke_kawasan_industri_km` 12,
  `kepadatan_penduduk_per_km2` 6, `suhu_celsius` 4, `kelembapan_persen` 8)
  dan 10 baris duplikat

| Kolom                          | Deskripsi                                                |
| ------------------------------ | -------------------------------------------------------- |
| `kota`                         | Kota lokasi pengukuran                                   |
| `jarak_ke_kawasan_industri_km` | Jarak ke kawasan industri (km)                           |
| `kepadatan_penduduk_per_km2`   | Kepadatan penduduk per km²                               |
| `indeks_debu_halus`            | Indeks polutan debu halus (PM2.5)                        |
| `indeks_debu_kasar`            | Indeks polutan debu kasar (PM10)                         |
| `indeks_sulfur_dioksida`       | Indeks polutan sulfur dioksida (SO₂)                     |
| `indeks_karbon_monoksida`      | Indeks polutan karbon monoksida (CO)                     |
| `indeks_ozon`                  | Indeks polutan ozon (O₃)                                 |
| `indeks_nitrogen_dioksida`     | Indeks polutan nitrogen dioksida (NO₂)                   |
| `suhu_celsius`                 | Suhu udara (°C)                                          |
| `kelembapan_persen`            | Kelembapan udara (%)                                     |
| `bulan`                        | Bulan pengukuran (1–12)                                  |
| `musim`                        | Musim saat pengukuran (`Hujan` / `Kemarau`)              |
| `kategori_kualitas_udara`      | **Target** — `Baik`, `Sedang`, `Tidak Sehat`, `Berbahaya` |

---

## 🔄 Alur Analisis

### 1. Data Wrangling & Cleaning

- **Imputasi missing value** dengan median tiap kolom numerik agar tahan terhadap
  nilai ekstrem dan tidak membuang data.
- **Hapus duplikat** dengan `drop_duplicates()`: **719 → 709 baris**.
- **Hapus outlier** pada `suhu_celsius` dan `indeks_debu_halus` dengan filter
  persentil 5%–95%: **709 → 567 baris**.
- **Distribusi target setelah cleaning:**

| Kategori   | Jumlah |
| ---------- | ------ |
| Tidak Sehat | 163   |
| Sedang      | 145   |
| Baik        | 141   |
| Berbahaya   | 118   |

### 2. Preprocessing Manual

Urutan: encode target → split 80:20 → encode fitur (fit di train) → scaling (fit di train).

- **Mapping target:** `Baik` = 0, `Berbahaya` = 1, `Sedang` = 2, `Tidak Sehat` = 3
- **Split:** 453 data train / 114 data test (`test_size=0.2`, `random_state=42`)
- **Encoding:** `LabelEncoder` untuk `musim`, `OneHotEncoder` untuk `kota`
- **Scaling:** `MinMaxScaler` untuk 11 fitur numerik
- **Fitur akhir:** 20 fitur (11 numerik + 8 one-hot kota + 1 musim)

### 3. Pemodelan & Evaluasi

Random Forest dan KNN dilatih pada data train yang sama, lalu dievaluasi pada data
train dan test menggunakan Accuracy, Precision, Recall, dan F1-Score (macro).

---

## 📊 Hasil

| Model         | Accuracy Train | Accuracy Test | Precision Test | Recall Test | F1-Score Test |
| ------------- | -------------- | ------------- | -------------- | ----------- | ------------- |
| Random Forest | 1.000          | **0.886**     | 0.883          | 0.892       | 0.886         |
| KNN           | 0.726          | 0.579         | 0.614          | 0.597       | 0.595         |

**Interpretasi:**

- **Random Forest** adalah model terbaik di data testing dengan akurasi **88.6%**.
  Skor training yang sempurna (**1.000**) dibanding testing (**0.886**) menunjukkan
  indikasi **overfitting ringan** pada model.
- **KNN** berperforma rendah di train (**0.726**) maupun test (**0.579**) — cenderung
  **underfitting**.
- Berdasarkan analisis data di notebook, polutan **debu halus (PM2.5)** dan
  **sulfur dioksida (SO₂)** tampak menjadi pembeda paling kuat antar kategori,
  dan pola kualitas udara bervariasi antar kota dan musim.

---

## 📁 Project Structure

```
SRIFOTON-WORKSHOP-2026/
├── Dataset_kualitasUdara_Srifoton_Workshop.xlsx   # Dataset mentah (719 × 14)
├── Srifoton2026_WahyuPratama.ipynb                # Notebook analisis end-to-end
├── .gitignore                                     # Mengabaikan .venv, cache, checkpoints
└── README.md                                      # Dokumentasi proyek
```

> Folder `.venv/` (virtual environment lokal) tersedia di mesin pengembang namun
> tidak ikut di-commit karena sudah masuk `.gitignore`.

---

## 🚀 Cara Menjalankan

**Prerequisites:** Python 3.14+ dan Jupyter (atau VS Code dengan ekstensi Jupyter).

```bash
git clone https://github.com/WahyuPratama222/srifoton-2026-air-quality-analysis.git
cd srifoton-2026-air-quality-analysis

# (Opsional) buat virtual environment
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
# .venv\Scripts\activate         # Windows

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter ipykernel

# Jalankan notebook
jupyter lab Srifoton2026_WahyuPratama.ipynb
```

Atau buka `Srifoton2026_WahyuPratama.ipynb` di VS Code / Jupyter, pilih kernel
`.venv`, lalu jalankan semua cell dari atas ke bawah (informasi urutan cell ada
di setiap sel Markdown).

---

## 📝 Catatan & Keterbatasan

- Evaluasi per kelas belum ditampilkan (`classification_report` / `average=None`)
  dan belum ada analisis **feature importance** — klaim mengenai fitur paling
  dominan masih berupa interpretasi visual dari EDA.
- Kelas minoritas (`Berbahaya`, 118 data setelah cleaning) berpotensi memiliki
  precision/recall lebih rendah dan perlu ditinjau lebih lanjut untuk use case
  peringatan dini polusi.
- Dataset tidak menyertakan sumber/lisensi — file disediakan sebagai bagian dari
  Mini Challenge Workshop Srifoton 2026.

---

<div align="center">
  <sub>Dibuat dan dikembangkan oleh <strong>Wahyu Pratama</strong></sub>

<br /><br />

<a href="https://github.com/WahyuPratama222"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/wahyu-pratama-ptm"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://mail.google.com/mail/?view=cm&fs=1&to=wahyupratama110107@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>

</div>
