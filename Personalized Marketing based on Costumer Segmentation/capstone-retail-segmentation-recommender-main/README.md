# Segmentasi Pelanggan & Rekomendasi Produk untuk Personalized Retail Marketing

Proyek ini mengembangkan **model segmentasi pelanggan** berbasis RFM dan **sistem rekomendasi produk** yang menggabungkan:

- **Word2Vec** → untuk mempelajari kemiripan antar produk dari pola transaksi.
- **Riwayat pembelian pelanggan** → untuk menangkap produk yang paling sering dibeli dan keranjang terakhir pelanggan.

Tujuan akhirnya adalah mendukung **pemasaran retail yang dipersonalisasi**: pelanggan berbeda menerima pesan dan rekomendasi produk yang berbeda, sesuai perilaku dan nilai ekonominya.

---

## 👥 Anggota Tim

- **Aris**  
- **Rodiah Hasan Alaydrus**  
- **Safira Madania**

---

## 🎯 Tujuan Proyek

1. Membagi pelanggan ke dalam segmen yang mudah diinterpretasi menggunakan **RFM (Recency, Frequency, Monetary)** dan **clustering**.
2. Membangun **model rekomendasi produk** yang menggabungkan:
   - kemiripan produk dari **Word2Vec**, dan  
   - **riwayat pembelian** (keranjang terakhir + produk yang paling sering dibeli) tiap pelanggan.
3. Menyusun **strategi marketing spesifik per segmen** (Marketing Action Matrix) dan melakukan **validasi bisnis** terhadap hasil model.

---

## 🧱 Fitur Utama

### 1. Segmentasi Pelanggan (RFM + Clustering)

- Menghitung **Recency, Frequency, Monetary** (RFM) untuk tiap customer.
- Preprocessing (transformasi log & scaling) lalu clustering (mis. **K-Means**).
- Menghasilkan beberapa segmen pelanggan, misalnya:
  - **Ultra High Value**
  - **High-mid**
  - **Medium**
  - **Dormant**
  - **Low Spender**

### 2. Sistem Rekomendasi Produk (Word2Vec + Riwayat Pembelian)

- Membangun **product embeddings** menggunakan **Word2Vec** dari urutan produk di invoice (transaksi dianggap sebagai “kalimat produk”).
- Engine rekomendasi menggabungkan dua sinyal utama untuk setiap customer:
  - **Keranjang terakhir** → minat jangka pendek (short-term interest).
  - **Produk yang paling sering dibeli** → preferensi jangka panjang (long-term preference).
- Untuk setiap anchor (produk anchor di dua kategori di atas), diambil produk-produk yang paling mirip menurut Word2Vec, lalu:
  - difilter agar:
    - tidak merekomendasikan produk yang sudah pernah dibeli,
    - tidak menyertakan produk “free item”,
    - hanya menyertakan produk yang cukup populer.
  - disusun berdasarkan skor gabungan (kemiripan × bobot anchor).
- Evaluasi menggunakan **HitRate@K** (Top-5, Top-10, Top-20) dengan skenario **“next basket prediction”**.

### 3. Marketing Action Matrix

- Merancang aksi marketing berbeda per segmen, mencakup:
  - **Tujuan segmen** (retensi, upsell, win-back, dsb.)
  - **Pesan utama** & contoh konten
  - **Kanal Utama** (email, WhatsApp, push notif, iklan berbayar, media sosial, dll.)
  - **Strategi Konten**
  - **Ide kampanye** & **promosi dan durasinya**
  - **Trigger** (mis. X hari tidak transaksi)
  - **KPI** (retensi, reaktivasi, uplift revenue, dll.)
- Membedakan secara jelas:
  - **Aksi retensi** (untuk pelanggan yang masih aktif)  
  - **Aksi win-back** (untuk segmen Dormant / mulai pasif)

### 4. Business Validation

- **Behavioral validation**:  
  memastikan perilaku segmen (RFM + kontribusi revenue) konsisten dengan label segmen.
- **Marketing validation**:  
  menilai apakah strategi di Marketing Action Matrix **masuk akal** untuk tiap segmen.
- **Feasibility**:  
  menilai **kelayakan implementasi** (skala 1–5) per segmen dari sisi resource, ROI, dan kemampuan CRM/marketing automation.

---

## 🗂️ Struktur Repository

```bash
.
├── data/
│   ├── data.txt                   # link data yang dipakai
│
├── notebooks/
│   ├── 01_EDA_and_Cleaning.ipynb
│   ├── 02_RFM_Segmentation.ipynb
│   └── 03_Product_Recommendation_Word2Vec.ipynb
│
├── reports/
│   ├── Marketing_Action_Matrix.xlsx
│   └── Business_Validation_Report.pdf
│
├── requirements.txt
└── README.md
