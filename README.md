# 💳 Bank Loan Risk Analysis Dashboard

## 📘 Project Overview
Proyek ini menganalisis **risiko gagal bayar pinjaman nasabah** menggunakan dataset bank loan.  
Tujuan utama proyek adalah mengidentifikasi **faktor-faktor finansial dan demografis** yang paling berpengaruh terhadap **status gagal bayar (default)**.

Dashboard ini dibangun menggunakan **Power BI** dan menampilkan visualisasi interaktif seperti KPI, bar chart, dan scatter plot untuk mendukung pengambilan keputusan berbasis data.

---

## 🧩 Dataset Description
Dataset terdiri dari 1.150 baris data nasabah dengan 9 kolom utama:

| Kolom | Deskripsi | Tipe Data |
|-------|------------|-----------|
| `age` | Usia nasabah | Integer |
| `ed` | Level pendidikan (1–5) | Integer |
| `employ` | Lama bekerja (tahun) | Integer |
| `address` | Lama tinggal di alamat (tahun) | Integer |
| `income` | Pendapatan tahunan nasabah | Integer |
| `debtinc` | Rasio total hutang terhadap pendapatan | Float |
| `creddebt` | Hutang kartu kredit | Float |
| `othdebt` | Hutang lainnya | Float |
| `default` | Status gagal bayar (1 = gagal bayar, 0 = lancar) | Float |

---

## 🧹 Data Cleaning & Preparation
1. Menghapus nilai kosong pada kolom `default` (450 baris kosong).  
2. Membuat variabel turunan:
   - `totaldebt` = `creddebt` + `othdebt`  
   - `debt_to_income` = `totaldebt` / `income`  
   - `debt_per_year` = `totaldebt` / (`employ` + 1)
3. Mengonversi tipe data menjadi numerik (decimal untuk rasio, integer untuk kategori).
4. Melakukan eksplorasi statistik awal menggunakan Python (`pandas.describe()` dan `pandas.info()`).

---

## 📊 Dashboard Features

### 1️⃣ KPI Utama
- **Total Peminjam:** 700 nasabah  
- **Gagal Bayar:** 183 nasabah  
- **Default Rate:** 26%  

### 2️⃣ Analisis Faktor Risiko
- **Rata-rata Pendapatan vs Status Gagal Bayar**  
  → Nasabah gagal bayar memiliki rata-rata pendapatan lebih rendah.
- **Rata-rata Debt-to-Income vs Default**  
  → Rasio utang yang tinggi meningkatkan peluang gagal bayar.
- **Rata-rata Default berdasarkan Lama Kerja (Employ)**  
  → Semakin lama masa kerja, semakin kecil risiko gagal bayar.

### 3️⃣ Scatter Plot (Hubungan Income dan Debt-to-Income)
Menunjukkan pola yang jelas bahwa **nasabah dengan pendapatan rendah dan rasio utang tinggi lebih sering gagal bayar**.

---

## 🎛️ Dashboard Filters (Slicer)
| Nama Slicer | Fungsi |
|--------------|---------|
| **Filter Demografi Nasabah (Usia & Lama Bekerja)** | Menyaring data berdasarkan usia dan lama masa kerja nasabah. |
| **Filter Kondisi Finansial (Pendapatan & Rasio Utang)** | Menyaring data berdasarkan tingkat pendapatan dan beban utang terhadap pendapatan. |

---

## 💡 Insights
- Tingkat gagal bayar mencapai **26%** dari total peminjam.  
- **Income rendah dan debt-to-income tinggi** adalah indikator kuat terjadinya gagal bayar.  
- Nasabah dengan **masa kerja lebih panjang (≥10 tahun)** memiliki risiko default yang jauh lebih rendah.

---

## 🛠️ Tools & Technologies
- **Power BI Desktop (2024)** → Visualisasi & Dashboard interaktif  
- **Python (pandas, matplotlib)** → Data cleaning & feature engineering  
- **Excel / CSV** → Penyimpanan dataset mentah  

---

## 🧠 Business Impact
Analisis ini dapat membantu tim kredit untuk:
- Menyusun **kebijakan pemberian pinjaman yang lebih selektif**.  
- Menentukan **profil nasabah berisiko tinggi**.  
- Meningkatkan akurasi dalam **penilaian kelayakan kredit (credit scoring)**.

---

## 📎 File Structure
📁 Bank-Loan-Risk-Analysis
├── data/
│ └── bankloans.csv
│ └── cleaned_bankloan.csv
├── dashboard/
│ └── PowerBi-Bank.pbix
├── notebooks/
│ └── bank_loan_analysis.ipynb
└── README.md


---

## 👤 Author
**Hardy Gustino**  
Data Analyst | Power BI & Python Enthusiast  
📧 [hardygustino815@gmail.com]
📊 [LinkedIn](https://www.linkedin.com/in/hardygustino/) • [GitHub](https://github.com/hardygustino)

---

## 🏁 Summary
> Dashboard ini berhasil memvisualisasikan hubungan antara **pendapatan, rasio utang, dan masa kerja** terhadap risiko gagal bayar.  
> Proyek ini menunjukkan kemampuan Hardy dalam **data cleaning, feature engineering, serta pembuatan dashboard interaktif di Power BI**.

