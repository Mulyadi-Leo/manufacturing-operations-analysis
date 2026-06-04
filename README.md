# 🏭 Manufacturing Operations Analysis

**Tools:** Python (Pandas, Matplotlib, Seaborn) · SQL (SQLite)  
**Dataset:** [AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) — 10.000 records mesin industri  
**Author:** Mulyadi | [LinkedIn](https://linkedin.com/in/justmulyadi) | [GitHub](https://github.com/Mulyadi-Leo)

---

## 🎯 Latar Belakang

Kerusakan mesin yang tidak terduga adalah salah satu masalah paling mahal
di lingkungan produksi — bukan hanya dari sisi biaya perbaikan,
tapi juga dari sisi downtime yang menghentikan seluruh lini produksi.

Sebagai seseorang yang pernah langsung mengelola operasional produksi,
saya tahu bahwa keputusan di lapangan sering dibuat berdasarkan intuisi
dan pengalaman — bukan data. Project ini mencoba menjawab pertanyaan
yang sering muncul di lapangan menggunakan pendekatan berbasis data.

---

## ❓ Pertanyaan yang Dijawab

1. Tipe mesin mana yang paling sering bermasalah di lapangan?
2. Dari semua jenis kerusakan yang terjadi, mana yang paling dominan?
3. Apakah ada perbedaan kondisi mesin yang nyata antara saat normal dan saat terjadi failure?
4. Setelah berapa lama pemakaian tool, risiko kerusakan mulai meningkat?
5. Apakah mesin yang dipaksa berputar lebih cepat lebih mudah rusak?

---

## 🗄️ Dataset

| Kolom | Tipe | Penjelasan |
|-------|------|------------|
| UDI | Integer | ID unik setiap record (1–10.000) |
| Product ID | String | ID produk dengan prefix tipe mesin |
| Type | Kategori | Tipe kualitas mesin: L (Low), M (Medium), H (High) |
| Air temperature [K] | Float | Suhu udara sekitar mesin dalam Kelvin |
| Process temperature [K] | Float | Suhu proses produksi dalam Kelvin |
| Rotational speed [rpm] | Integer | Kecepatan rotasi mesin dalam RPM |
| Torque [Nm] | Float | Torque/tekanan yang dihasilkan mesin |
| Tool wear [min] | Integer | Akumulasi waktu pemakaian tool dalam menit |
| Machine failure | Integer | Target — 0 = Normal, 1 = Failure |
| TWF | Integer | Tool Wear Failure |
| HDF | Integer | Heat Dissipation Failure |
| PWF | Integer | Power Failure |
| OSF | Integer | Overstrain Failure |
| RNF | Integer | Random Failure |

> **Catatan:** Kolom TWF, HDF, PWF, OSF, dan RNF adalah sub-kategori penyebab dari Machine failure.

---

## 📊 Hasil Analisis

### Distribusi Data
- Total records: **10.000**
- Kondisi Normal: **9.661 (96.61%)**
- Machine Failure: **339 (3.39%)**
- Missing values: **Tidak ada**

---

### 1. Failure Rate per Tipe Mesin

| Tipe | Total Unit | Total Failure | Failure Rate |
|------|-----------|---------------|--------------|
| L (Low) | 6.000 | 235 | 3.92% |
| M (Medium) | 2.997 | 83 | 2.77% |
| H (High) | 1.003 | 21 | 2.09% |

> Mesin kualitas lebih tinggi terbukti lebih andal. Mesin tipe L mendominasi
> jumlah unit di lapangan sekaligus memiliki failure rate tertinggi.

---

### 2. Distribusi Jenis Failure

| Jenis Failure | Total Kejadian |
|---------------|---------------|
| Heat Dissipation Failure | 115 |
| Overstrain Failure | 98 |
| Power Failure | 95 |
| Tool Wear Failure | 46 |
| Random Failure | 19 |

> Heat Dissipation Failure paling dominan — sistem pendingin
> adalah titik lemah utama yang perlu diprioritaskan.

---

### 3. Kondisi Operasional Normal vs Failure

| Kondisi | Total | Avg Torque (Nm) | Avg Tool Wear (min) | Avg RPM |
|---------|-------|-----------------|---------------------|---------|
| Normal | 9.661 | 39.63 | 106.7 | 1.540 |
| Failure | 339 | 50.17 | 143.8 | 1.497 |

> Torque naik **26%** dan tool wear naik **35%** saat failure terjadi.
> Lonjakan torque berpotensi dijadikan early warning signal.

---

### 4. Failure Rate per Tool Wear Range

| Tool Wear Range | Total | Failure Rate |
|-----------------|-------|--------------|
| 0–50 menit | 2.396 | 2.17% |
| 51–100 menit | 2.271 | 2.33% |
| 101–150 menit | 2.295 | 2.18% |
| 151–200 menit | 2.276 | 2.90% |
| 200+ menit | 762 | **15.49%** |

> Failure rate melonjak hampir **5x lipat** setelah 200 menit pemakaian.
> Batas 200 menit bisa dijadikan standar penggantian tool yang terukur.

---

### 5. Failure Rate per RPM Range

| RPM Range | Total | Failure Rate |
|-----------|-------|--------------|
| 1168–1400 rpm | 1.870 | **12.67%** |
| 1401–1600 rpm | 5.417 | 0.98% |
| 1601–1800 rpm | 1.985 | 0.60% |
| 1800+ rpm | 728 | 5.08% |

> Berlawanan dengan asumsi umum — mesin RPM rendah justru paling rentan.
> Sweet spot operasional ada di range **1401–1600 rpm**.

---

## 💡 Rekomendasi

| Prioritas | Rekomendasi | Dasar Data |
|-----------|-------------|------------|
| 🔴 Tinggi | Jadwalkan perawatan sistem pendingin secara rutin | HDF paling dominan (115 kasus) |
| 🔴 Tinggi | Tetapkan batas penggantian tool di 200 menit | Failure rate melonjak 5x setelah 200 menit |
| 🟡 Sedang | Monitor torque sebagai early warning signal | Torque naik 26% saat failure |
| 🟡 Sedang | Jaga RPM operasional di range 1401–1600 rpm | Sweet spot dengan failure rate 0.98% |
| 🟢 Rutin | Tingkatkan frekuensi inspeksi mesin tipe L | Failure rate tertinggi di 3.92% |

---

## 📁 Struktur Repository

```
manufacturing-operations-analysis/
│
├── README.md
├── manufacturing_operations_analysis.ipynb
└── results/
    ├── 01_machine_type.png
    ├── 02_failure_types.png
    ├── 03_toolwear_failure.png
    ├── 04_toolwear_range.png
    ├── 05_rpm_failure.png
    ├── 06_rpm_torque_scatter.png
    └── 07_operational_comparison.png
```

---

## 🛠️ Cara Reproduksi

1. Download dataset dari [Kaggle](https://www.kaggle.com/datasets/stephanmatzka/predictive-maintenance-dataset-ai4i-2020)
2. Upload ke Google Drive di folder `Portfolio/manufacturing-analysis/`
3. Buka notebook di Google Colab
4. Jalankan semua cell secara berurutan

---

## 💼 Skills yang Didemonstrasikan

- SQL (SQLite via Python) untuk eksplorasi dan agregasi data
- Python — Pandas untuk data manipulation
- Visualisasi dengan Matplotlib dan Seaborn
- Interpretasi data dalam konteks operasional bisnis nyata
- Dokumentasi analisis yang terstruktur dan komunikatif
