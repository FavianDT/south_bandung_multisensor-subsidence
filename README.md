# Multi-Sensor Spatial Analysis: Land Subsidence, Built-Up Density, and Rainfall Dynamics in South Bandung

Analisis geospasial multi-sensor untuk mengevaluasi korelasi antara **laju penurunan muka tanah (*land subsidence*)**, **kepadatan lahan terbangun (NDBI)**, dan **akumulasi curah hujan ekstrem** di koridor Bandung Selatan (Buahbatu, Bojongsoang, Dayeuhkolot, Baleendah, Rancasari, dan Gedebage).

---

## 🎯 Latar Belakang & Tujuan
Cekungan Bandung bagian selatan berdiri di atas endapan sedimen danau purba yang lunak serta mengalami urbanisasi dan industrialisasi pesat. Proyek ini mengintegrasikan data radar, optik, dan atmosfer untuk:
1. Memetakan distribusi spasial lahan terbangun (`NDBI > 0`) terhadap zona laju penurunan muka tanah.
2. Mengidentifikasi lokasi titik risiko ekstrem (*spatial outliers* dengan kepadatan bangunan tinggi di atas zona amblesan kritis `> 5 cm/tahun`).
3. Mengelompokkan gugusan titik ekstrem menjadi klaster kawasan industri dan komersial prioritas menggunakan algoritma **DBSCAN**.

---

## 🛰️ Sumber Data & Teknologi
* **Land Subsidence:** Global Subsidence Prediction Dataset (`projects/sat-io/open-datasets/global_subsidence/Final_subsidence_prediction_recoded`) via Google Earth Engine.
* **Built-Up Index (NDBI):** Sentinel-2 Surface Reflectance Harmonized (`COPERNICUS/S2_SR_HARMONIZED`, komposit median bebas awan 2025, resolusi 10–20m).
* **Precipitation Data:** JAXA GSMaP v8 Operational (`JAXA/GPM_L3/GSMaP/v8/operational`, band `hourlyPrecipRateGC`).
* **Tools & Libraries:** Google Earth Engine (Python API), Google Colab, `geemap`, `rioxarray`, `pandas`, `scikit-learn` (DBSCAN), `seaborn`.

---

## 📊 Ringkasan Temuan Utama

### 1. Dominasi Spasial Zona Kritis (`> 5 cm/tahun`)
Dari total area terbangun (`NDBI > 0`) yang diekstraksi pada resolusi 30m (UTM Zone 48S / `EPSG:32748`):
* **83,8% (81.818 piksel / ~7.363 Ha)** bangunan di koridor Bandung Selatan berada di zona laju penurunan tanah **Sangat Tinggi (`> 5 cm/tahun`)**, dengan rata-rata NDBI tertinggi (**`0,1502`**) dan median **`0,1578`**.
* **14,6% (14.244 piksel / ~1.282 Ha)** berada di zona **Rendah (`< 1 cm/tahun`)**.
* **1,6% (1.611 piksel / ~145 Ha)** berada di zona **Tinggi (`2–5 cm/tahun`)**.

### 2. Top 5 Klaster Kawasan Risiko Ekstrem (`DBSCAN`, radius 250m)
Penyaringan *outlier* (`NDBI > 0,38` di zona `> 5 cm/tahun`) menghasilkan klaster kompleks industri dan komersial berikut:

| Peringkat | Cluster ID | Est. Luas Ekstrem | NDBI Maks | Koordinat Pusat (`Lat, Lon`) | Koridor Geografis |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1** | `Cluster 9` | **2,34 Ha** | **0,640** | `-6.9720, 107.6153` | Industri Dayeuhkolot – Cisirung |
| **2** | `Cluster 7` | **2,34 Ha** | 0,464 | `-6.9652, 107.6138` | Industri Moh. Toha – Mengger |
| **3** | `Cluster 2` | **1,35 Ha** | 0,493 | `-6.9309, 107.6477` | Komersial Soekarno-Hatta – Buahbatu |
| **4** | `Cluster 10` | **1,17 Ha** | 0,463 | `-6.9761, 107.6024` | Industri Katapang – Terusan Cibaduyut |
| **5** | `Cluster 8` | **0,90 Ha** | 0,434 | `-6.9683, 107.6184` | Industri Pasawahan – Dayeuhkolot Timur |

---

## 🚀 Cara Menjalankan Proyek
1. Buka notebook `notebooks/south_bandung_subsidence_analysis.ipynb` di **Google Colab**.
2. Jalankan autentikasi Google Earth Engine (`ee.Authenticate()`) dan masukkan **Google Cloud Project ID** Anda.
3. Jalankan seluruh sel secara berurutan untuk mengekstrak raster multi-band, menghitung statistik distribusi NDBI, dan memvisualisasikan peta klaster interaktif.
