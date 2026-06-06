# 🌿 High-Resolution Mangrove Mapping in Brebes: Comparative Analysis of NDVI and Resampled Mangrove Vegetation Index (MVI) via Sentinel-2

Ekosistem skrip **Google Earth Engine (GEE)** untuk mendeteksi, memetakan, dan menghitung luasan hutan mangrove di kawasan pesisir Kabupaten Brebes menggunakan citra satelit **Sentinel-2**. Repositori ini mengomparasikan akurasi ekstraksi berbasis indeks vegetasi konvensional (**NDVI**) dengan indeks spesifik mangrove (**MVI**) yang dioptimalkan lewat teknik *spatial resampling* 10 meter.

---

## 📌 1. Alur Arsitektur Sistem

Proyek ini mengeksplorasi spektrum gelombang elektromagnetik dari Sentinel-2 (Kanal *Green, Red, NIR,* dan *SWIR-1*) untuk mengisolasi vegetasi mangrove dari objek sekitar seperti badan air laut, tambak, dan vegetasi darat non-mangrove.

```metasql
🧭 PIPELINE KOMPARASI INDEKS MANGROVE BREBES
├── 🟢 Skrip 1: Pipeline NDVI & Segmentasi NDWI (Dual-Masking)
│   ├── Cloud Masking QA60 & Skala Reflektansi (1/10000)
│   ├── Kalkulasi NDVI (B8/B4) & NDWI (B3/B8) untuk Pemisahan Air-Darat
│   └── Ekstraksi Thresholding Mangrove Tradisional (NDVI > 0.45)
│
└── 🟠 Skrip 2: Pipeline MVI (Resampled SWIR)
    ├── Cloud Masking QA60 & Ekstraksi Median Komposit 2025
    ├── Spatial Reprojection SWIR (B11) dari Resolusi 20m ke 10m (CRS B8 Matching)
    └── Kalkulasi Mangrove Vegetation Index (MVI) dengan Ambang Batas Nyata (> 4.5)
```

---

## 🛠️ 2. Katalog Modul & Tautan Skrip GEE

Seluruh skrip di bawah ini siap dijalankan secara interaktif melalui Google Earth Engine Code Editor:

| Modul | Fokus Analisis | Deskripsi Teknikal & Parameter Utama | Akses Skrip |
| :---: | :--- | :--- | :---: |
| **Skrip 1** | **NDVI & NDWI Land-Water Masking** | Menggunakan kombinasi indeks NDVI ($\ge 0.45$) untuk deteksi kanopi hijau dan NDWI ($0.1$) sebagai separator garis pantai (masking air vs daratan) berskala 10m. | [Buka Skrip 1 🔗](https://code.earthengine.google.com/fff74f89b51c4711ae817275fe149661) |
| **Skrip 2** | **MVI with Resampled SWIR-1 Band** | Melakukan peningkatan resolusi spasial (*upsampling*) pada saluran SWIR (Band 11) menjadi 10 meter untuk menghitung indeks MVI ($\ge 4.5$) guna menekan *error matrix* pada zona intertidal. | [Buka Skrip 2 🔗](https://code.earthengine.google.com/7ded55e2352b66d362c71eb6e474ab42) |

---

## 📐 3. Landasan Metodologi & Formulasi Spektral

### A. Normalized Difference Vegetation Index (NDVI)
Digunakan pada Skrip 1 sebagai indikator dasar kerapatan klorofil daun vegetasi pesisir:

$$NDVI = \frac{\text{B8} - \text{B4}}{\text{B8} + \text{B4}}$$

### B. Normalized Difference Water Index (NDWI)
Diterapkan untuk memisahkan objek air laut/tambak (NDWI $\ge 0.1$) dari daratan (NDWI $< 0.1$) guna melokalisir area survei mangrove:

$$NDWI = \frac{\text{B3} - \text{B8}}{\text{B3} + \text{B8}}$$

### C. Mangrove Vegetation Index (MVI)
Diterapkan pada Skrip 2. Indeks ini memanfaatkan sensitivitas saluran SWIR-1 (Band 11) yang mampu menyerap kelembapan tanah intertidal bawah kanopi mangrove secara optimal, membedakannya secara tajam dari vegetasi darat biasa:

$$MVI = \frac{\text{B8} - \text{B3}}{\text{B11}_{\text{10m}} - \text{B3}}$$

> [!TIP]
> **Teknik Resampling Proyeksi GEE:**
> Karena Band 11 (SWIR) bawaan Sentinel-2 memiliki resolusi asli 20 meter, fungsi `.reproject()` dipanggil dengan mencocokkan sistem koordinat (*CRS*) dan skala 10 meter milik Band 8 (NIR). Hal ini mencegah terjadinya pergeseran piksel (*pixel misalignment*) saat kalkulasi indeks MVI dilakukan.

---

## 📊 4. Visualisasi & Tampilan Peta

Kedua skrip memberikan pendekatan visualisasi yang berbeda untuk mempermudah analisis spasial:
* **Skrip 1 (True Color & Single Palette):** Menampilkan latar belakang kanal warna asli RGB (`B4/B3/B2`) dipadukan dengan *layer overlay* mangrove berwarna **hijau solid** tunggal yang kontras di atas wilayah daratan.
* **Skrip 2 (False Color SWIR Composite):** Menggunakan kombinasi band `B11_10m / B8 / B3`. Pada visualisasi ini, vegetasi mangrove akan tampak dengan rona warna jingga/merah kecokelatan yang khas, memudahkan verifikasi visual batas terluar hutan lindung.

---

## 🚀 5. Panduan Operasional Run Skrip

1. **Akses Link Editor:** Klik salah satu tautan skrip di atas sesuai dengan metode indeks yang ingin Anda evaluasi.
2. **Definisi Variabel AOI:** Skrip telah dikonfigurasi menggunakan geometri kustom persegi panjang (`ee.Geometry.Rectangle`) untuk wilayah pesisir Brebes, Jawa Tengah.
3. **Eksekusi:** Klik tombol **Run** di panel atas layar GEE.
4. **Analisis Konsol:** Lihat hasil kalkulasi reduksi piksel (`ee.Reducer.sum()`) pada tab **Console** di sebelah kanan. Skrip secara otomatis menampilkan total luas hutan mangrove terdeteksi dalam satuan **Hektar (Ha)** dan **Kilometer Persegi ($\text{Km}^2$)**.

---

## 👥 6. Kolaborasi & Sitasi Peneliti

Repository ini dirancang terbuka untuk keperluan pemantauan ekosistem pesisir, riset karbon biru (*blue carbon*), dan inventarisasi kehutanan daerah.
Berteman di Linkedin https://www.linkedin.com/in/rosyid-paundra/
