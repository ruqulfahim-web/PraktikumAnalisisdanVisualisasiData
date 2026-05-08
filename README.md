
# LAPORAN AKHIR  !

## Analisis Kinerja Penjualan E-commerce (Tahun 2023)

### Tujuan Proyek  
Proyek ini bertujuan untuk mengevaluasi performa penjualan pada sebuah platform e-commerce guna mengetahui pola penjualan, efektivitas pemasaran (iklan), serta segmentasi pelanggan. Hasil analisis diharapkan dapat menjadi dasar pengambilan keputusan strategis untuk meningkatkan pendapatan dan efisiensi bisnis.

### Anggota Kelompok  
- **Aditya Dwiki Kurniawan** | XI RPL 8 | 1  
- **Fahim Ahda Maula** | XI RPL 8 | 16  

---

## 1. Business Question  
Analisis dilakukan untuk menjawab pertanyaan bisnis berikut:

1. **Tren Penjualan:** Bagaimana pola perubahan penjualan selama tahun 2023?  
2. **Efektivitas Iklan:** Seberapa besar pengaruh anggaran iklan terhadap peningkatan penjualan?  
3. **Kategori Underperformer:** Produk kategori apa yang memiliki nilai ROI (Return on Investment) iklan paling rendah?  
4. **Segmentasi Pelanggan:** Bagaimana karakteristik pelanggan berdasarkan metode **RFM** (Recency, Frequency, Monetary)?

---

## 2. Data Wrangling  
Tahapan persiapan dan pembersihan data meliputi:

1. **Menangani Missing Value**  
   - Nilai kosong pada kolom **Total_Sales** diisi menggunakan perhitungan:  
     **Total_Sales = Quantity × Price_Per_Unit**

2. **Perubahan Format Data**  
   - Kolom **Order_Date** diubah ke format **datetime** agar dapat dianalisis berdasarkan waktu (harian/bulanan).

3. **Pengecekan Validitas Data**  
   - Memastikan tidak terdapat nilai tidak wajar, misalnya **Price_Per_Unit bernilai negatif** atau Quantity tidak logis.

---

## 3. Insight dan Temuan Analisis  

### 3.1 Tren Penjualan  
<img width="833" height="487" alt="data_tren_penjualan" src="https://github.com/user-attachments/assets/a42269ed-a680-4913-8411-8fe758765187" />
  

- Penjualan mengalami perubahan yang **fluktuatif** pada setiap bulan sepanjang tahun 2023.  
- Fluktuasi ini mengindikasikan adanya faktor musiman, promosi tertentu, atau perubahan permintaan pasar yang perlu dianalisis lebih lanjut.

---

### 3.2 Efektivitas Iklan dan ROI  
<img width="910" height="547" alt="data_efisiensi_iklan" src="https://github.com/user-attachments/assets/59512636-33e1-45e0-b536-92dd275a1dcd" />


- **Korelasi sangat lemah:** hubungan antara **Ad_Budget** dan **Total_Sales** hanya sebesar **0,035**, sehingga pengaruh iklan terhadap penjualan pada dataset ini tergolong sangat kecil.  
- **ROI tertinggi:** kategori **Electronics** memiliki performa iklan terbaik dengan ROI sebesar **1,43**.  
- **ROI terendah:** kategori **Gadget** menjadi kategori dengan performa terendah dengan ROI sebesar **0,94**.

---

### 3.3 Analisis Prediksi (Regresi Linear)  
- Model regresi linear untuk memprediksi penjualan berdasarkan anggaran iklan menghasilkan **R-squared = -0,07**.  
- Nilai R-squared negatif menunjukkan model **lebih buruk daripada prediksi rata-rata**, sehingga **Ad_Budget belum efektif** digunakan sebagai satu-satunya variabel prediktor penjualan pada data ini.

---

### 3.4 Distribusi Produk Underperformer  
<img width="691" height="470" alt="sebaranproduk" src="https://github.com/user-attachments/assets/2c01a1fa-b1b7-41e5-a4a5-f988e63393fd" />
  

- Kategori **Gadget** memiliki jumlah transaksi paling tinggi, namun kontribusi keuntungan/efektivitas iklannya masih kurang optimal dibanding kategori lain.  
- Hal ini mengindikasikan perlunya evaluasi strategi harga, margin, atau strategi promosi pada kategori tersebut.

---

### 3.5 Heatmap Korelasi  
<img width="570" height="374" alt="petakorelasi" src="https://github.com/user-attachments/assets/3876025c-d60d-48b9-98db-95a431b3f511" />
  

- Heatmap korelasi digunakan untuk melihat hubungan antar variabel pada dataset.  
- Dari hasil korelasi, hubungan **Ad_Budget** terhadap **Total_Sales** terlihat sangat rendah, sehingga perlu mempertimbangkan variabel lain (misalnya diskon, channel marketing, rating produk, dll.) untuk analisis lanjutan.

---

## 4. Dataset dan Segmentasi Pelanggan  

### 4.1 Penjelasan Kolom Dataset  

| Kolom | Keterangan |
|------|------------|
| Order_ID | ID unik setiap transaksi |
| CustomerID | ID unik pelanggan |
| Order_Date | Tanggal transaksi dilakukan |
| Product_Category | Jenis kategori produk yang dibeli |
| Quantity | Jumlah produk yang dibeli |
| Price_Per_Unit | Harga per unit produk |
| Ad_Budget | Anggaran iklan yang digunakan |
| Total_Sales | Total nilai penjualan (Quantity × Price_Per_Unit) |

---

### 4.2 Contoh Hasil Analisis RFM  
Berikut contoh hasil segmentasi pelanggan menggunakan metode RFM:

| CustomerID | Recency (Hari) | Frequency (Transaksi) | Monetary (Total Belanja) |
|-----------|-----------------|------------------------|---------------------------|
| 50012 | 17 | 4 | Rp8.562.000 |
| 50028 | 14 | 4 | Rp8.983.000 |
| 50031 | 22 | 3 | Rp9.433.000 |

Interpretasi singkat:
- **Recency** kecil → pelanggan baru saja bertransaksi (lebih “aktif”).  
- **Frequency** tinggi → pelanggan sering bertransaksi (loyal).  
- **Monetary** tinggi → pelanggan bernilai tinggi (high value customer).

---

## 5. Rekomendasi Strategis  
Berdasarkan hasil analisis, rekomendasi yang dapat diterapkan:

1. **Pengalihan Anggaran Iklan**  
   - Alihkan sebagian anggaran iklan dari kategori **Gadget** ke **Electronics** karena ROI Electronics lebih tinggi.

2. **Program Clearance Sale untuk Gadget**  
   - Terapkan diskon/clearance sale pada kategori **Gadget** untuk mempercepat perputaran stok dan meningkatkan daya tarik pembelian.

3. **Pemasaran Berbasis RFM**  
   - Gunakan segmentasi RFM untuk strategi personalisasi, misalnya:  
     - Reward untuk pelanggan loyal (Frequency tinggi)  
     - Promo reaktivasi untuk pelanggan yang lama tidak transaksi (Recency tinggi)  
     - Penawaran eksklusif untuk pelanggan bernilai tinggi (Monetary tinggi)

4. **Evaluasi Strategi Marketing**  
   - Karena hubungan iklan dan penjualan sangat rendah, pertimbangkan strategi lain seperti **SEO, media sosial, influencer, email marketing, dan program loyalitas**.
