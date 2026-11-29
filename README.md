# Forest Aboveground Biomass Density (AGBD) — East Kalimantan (2020)

| Atribut | Keterangan |
| --- | --- |
| **Judul Aplikasi** | Forest Aboveground Biomass Density (AGBD) — East Kalimantan (2020) |
| **Nama** | Ariel Khan |
| **NIM** | V126241001 |
| **Mata Kuliah** | Pemrograman Spasial|
| **Tanggal** | 16 November 2026|

---

## Tautan Penting

* **GEE App:** https://ee-arielkhanstudy.projects.earthengine.app/view/forest-aboveground-biomass-density-agbd
* **GEE Code / Script:** https://code.earthengine.google.com/?scriptPath=users%2Farielkhanstudy%2FCITRA_SATELITE%3APemongraman%20Spatial_Wilayah%20Kaltim
* **Repository Asal Analisis :** https://github.com/arielkhanstudy-hub/regresi_rf_v126241001.git

---

## 1. Latar Belakang dan Tujuan Aplikasi

Informasi spasial mengenai **Aboveground Biomass Density (AGBD)** pada kawasan hutan diperlukan untuk mendukung pemantauan stok biomassa, pengelolaan hutan berkelanjutan, dan analisis tutupan lahan. Pemrosesan data geospasial berskala provinsi seperti **Kalimantan Timur** di perangkat lokal sering menghadapi keterbatasan memori maupun waktu komputasi.

Aplikasi Google Earth Engine (GEE) ini ditujukan bagi **mahasiswa, peneliti, perencana wilayah, dan pengguna awam** agar dapat mengeksplorasi estimasi biomassa atas permukaan hutan di **Kalimantan Timur** secara interaktif melalui peramban web tanpa perlu mengolah data mentah secara lokal. Tujuannya adalah menyajikan peta estimasi AGBD berbasis model regresi spasial beserta metrik evaluasi model dan inspeksi nilai per piksel secara jelas dan mudah diakses.

---

## 2. Sumber Data dan Konten

### Hasil Analisis yang Digunakan dan Alasan Pemilihan

Aplikasi ini menggunakan hasil analisis regresi **Random Forest (`ee.Classifier.smileRandomForest` dengan mode `REGRESSION`)** dari alur kerja pemodelan biomassa hutan (**Tugas 2**) sebagai kelanjutan dari pembahasan tutupan lahan dan kawasan hutan pada kajian sebelumnya. Pendekatan regresi Random Forest dipilih karena mampu menangkap pola non-linier antara fitur *embedding* satelit dan biomassa referensi, sekaligus menghasilkan metrik evaluasi ($R^2$, $\text{RMSE}$, korelasi Pearson $r$) serta peringkat kepentingan fitur (*feature importance*) dalam satu alur kerja GEE.

### Dataset / Aset yang Dimuat

| Nama Dataset / Aset | ID / Sumber di GEE | Periode / Tahun | Peran dalam Skrip |
| --- | --- | --- | --- |
| **Batas Administrasi Provinsi** | `FAO/GAUL/2015/level1` (`ADM1_NAME = 'Kalimantan Timur'`) | Referensi GAUL 2015 (digunakan sebagai AOI Kalimantan Timur) | Menentukan batas wilayah kajian (*Area of Interest* / AOI) |
| **MODIS Land Cover Type** | `MODIS/061/MCD12Q1` (band `LC_Type1`, kelas 1–5) | `2020-01-01` s.d. `2021-01-01` (tahun 2020) | Mengidentifikasi area hutan dan membentuk *forest mask* / poligon AOI hutan |
| **GEDI L4B Gridded AGBD** | `LARSE/GEDI/GEDI04_B_002` (band `MU` $\rightarrow$ `AGBD`) | Produk gridded referensi 2020 (`Mg/ha`) | Variabel target referensi untuk *sampling*, *training*, *testing*, dan inspeksi piksel |
| **Google Satellite Embedding V1** | `GOOGLE/SATELLITE_EMBEDDING/V1/ANNUAL` | `2020-01-01` s.d. `2021-01-01` (tahunan 2020) | Variabel prediktor (*feature bands*) yang di-*resample* ke proyeksi dan skala GEDI |

---

## 3. Fitur dan Komponen Aplikasi

### Tabel Komponen Aplikasi

| Nama Komponen | Fungsi | Letak di Aplikasi | Status Minimal Praktikum |
| --- | --- | --- | --- |
| **Identitas & Judul Aplikasi** | Menampilkan judul aplikasi, wilayah kajian (*East Kalimantan — 2020*), ringkasan dataset/model, nama/NIM, dan tautan GitHub | Panel Kiri (`leftPanel`, bagian atas) | Terpenuhi |
| **Layer Manager (Checkbox)** | Menyalakan atau mematikan visibilitas *layer* yang dimuat di peta (`East Kalimantan Province`, `MODIS Land Cover 2020`, `Forest Mask`, `Forest Only`, `Forest AOI`, `GEDI ABGD (Mg/ha)`, `Google Satellite Embedding`, `Satellite Embedding 1km`, `AGBD Estimate (Mg/ha)`) | Panel Kiri (`leftPanel`) | Terpenuhi |
| **Legenda Warna AGBD & GEDI** | Menampilkan gradasi warna (`0` hingga `600+ Mg/ha`) untuk peta estimasi AGBD dan referensi GEDI AGBD | Panel Kiri (`leftPanel`) | Terpenuhi |
| **Slider Opacity Layer** | Mengatur tingkat transparansi (`0` sampai `1`, langkah `0.05`) pada *layer* `AGBD (Mg/ha)` dan `GEDI AGBD` | Panel Kiri (`leftPanel`) | Terpenuhi |
| **Pixel Inspector (`Map.onClick`)** | Menampilkan koordinat klik (`Lon`, `Lat`), nilai `AGBD Estimation`, nilai `GEDI AGBD`, serta nilai *band* *Satellite Embedding* pada piksel terpilih | Panel Kiri (`leftPanel`, bagian bawah) | Terpenuhi |
| **Ringkasan Statistik AGBD** | Menampilkan nilai `Mean`, `Median`, `Std Dev`, `Min`, dan `Max` (`Mg/ha`) hasil estimasi AGBD di area hutan | Panel Kanan (`rightPanel`) | Terpenuhi |
| **Metrik Evaluasi & Info Training** | Menampilkan `R²`, `RMSE`, `Pearson r`, parameter RF (`Number of Trees: 500`, `Variables per Split: 8`), rasio *split* (`70%` / `30%`), jumlah *band* dan sampel | Panel Kanan (`rightPanel`) | Terpenuhi |
| **Grafik Scatter & Top 10 Predictors** | Menampilkan *scatter plot* *Observed vs Predicted AGBD* (`test set`) dan grafik batang *Top 10 Predictors* berdasarkan *relative importance (%)* | Panel Kanan (`rightPanel`) | Terpenuhi |

### Fitur Tambahan

* **Inspeksi Seluruh Band Embedding per Klik:** Saat pengguna mengklik lokasi dengan data valid di peta, *Pixel Inspector* menampilkan nilai estimasi AGBD dan GEDI sekaligus nilai seluruh *band* *Satellite Embedding* (`A00`, `A01`, `A02`, dan seterusnya) pada lokasi tersebut.
* **Kontrol Opacity Terpisah:** Tersedia *slider* khusus untuk mengatur transparansi *layer* estimasi AGBD dan *layer* GEDI AGBD secara mandiri.

---

## 4. Cara Menggunakan Aplikasi

1. **Buka Aplikasi & Tunggu Pemuatan Awal:** Buka tautan **GEE App** pada peramban, lalu tunggu hingga batas wilayah **Kalimantan Timur**, *layer* awal, serta statistik dan grafik pada panel kanan selesai dimuat.
* *Catatan:* Tambahkan tangkapan layar tampilan awal aplikasi di sini (`![Tampilan Awal Aplikasi](gambar_01.png)`).


2. **Atur Layer, Legenda, dan Transparansi:** Gunakan *checkbox* pada bagian **Layers** di panel kiri untuk mengaktifkan atau menyembunyikan *layer* (seperti `AGBD Estimate (Mg/ha)` atau `GEDI ABGD (Mg/ha)`), baca rentang nilai pada legenda (`0`–`600+ Mg/ha`), dan geser *slider opacity* sesuai kebutuhan perbandingan visual.
* *Catatan:* Tambahkan tangkapan layar pengaturan *layer* dan legenda di sini (`![Pengaturan Layer dan Legenda](gambar_02.png)`).


3. **Periksa Nilai Piksel & Performa Model:** Klik titik tertentu di dalam area hutan pada peta untuk melihat nilai estimasi AGBD, referensi GEDI, dan *band* *embedding* di **Pixel Inspector**, lalu amati metrik akurasi serta grafik *Observed vs Predicted* dan *Top 10 Predictors* di panel kanan.
* *Catatan:* Tambahkan tangkapan layar *Pixel Inspector* dan panel kanan di sini (`![Pixel Inspector dan Performa Model](gambar_03.png)`).



---

## 5. Cara Kerja Singkat (Metode)

Secara ringkas, skrip menghubungkan **data geospasial GEE**, **model regresi Random Forest**, dan **widget UI (`ui.Panel`, `ui.Checkbox`, `ui.Slider`, `Map.onClick`, serta `ui.Chart`)** melalui alur berikut:

```text
[FAO/GAUL AOI Kaltim] + [MODIS MCD12Q1 Kelas 1-5]
        │
        ▼
[Forest Mask & Forest AOI (reduceToVectors)]
        │
        ├──▶ [GEDI L4B (MU -> AGBD)] ─────────────┐
        │                                         ▼
        └──▶ [Satellite Embedding V1 (reproject)] ──▶ [stack.sample() -> 70% Train / 30% Test]
                                                               │
                                                               ▼
                                                [smileRandomForest (REGRESSION)]
                                                               │
                        ┌──────────────────────────────────────┴──────────────────────────────────────┐
                        ▼                                                                             ▼
            [biomassPrediction & Stats]                                               [Evaluasi R², RMSE, r & Charts]
                        │                                                                             │
                        ▼                                                                             ▼
   [Map.layers() <-> Checkbox & Slider Opacity]                                            [rightPanel Labels & Charts]
   [Map.onClick() -> reduceRegion().evaluate() -> Pixel Inspector]

```

* **Widget ke Layer Peta:** Setiap *checkbox* pada `leftPanel` terhubung ke `layer.setShown(checked)`, sedangkan *slider* terhubung ke `agb_layer.setOpacity(v)` dan `gedi_layer.setOpacity(v)`.
* **Interaksi Klik ke Hasil Komputasi:** `Map.onClick` membentuk titik koordinat (`ee.Geometry.Point`), mengambil nilai piksel gabungan *embedding*, prediksi AGBD, dan GEDI lewat `reduceRegion()`, lalu memperbarui isi `inspectorContent` menggunakan `.evaluate()`.
* **Hasil Model ke Panel Kanan:** Nilai statistik (`agbd_stats`), metrik (`R2`, `RMSE`, `correlation`), serta jumlah sampel/fitur dihubungkan ke `ui.Label` melalui `.evaluate()`, sementara `testPrediction` dan `topImportance` dirender ke `ui.Chart`.

---

## 6. Hasil

Ketika skrip dijalankan pada wilayah **Kalimantan Timur (2020)**, aplikasi menghasilkan:

* **Peta Spasial Estimasi AGBD (`AGBD Estimate (Mg/ha)`):** Memvisualisasikan sebaran biomassa atas permukaan pada kawasan hutan Kalimantan Timur dengan rentang warna dari biomassa rendah hingga tinggi (`0` sampai `600+ Mg/ha`), berdampingan dengan data referensi GEDI (`GEDI ABGD (Mg/ha)`).
* **Statistik Distribusi & Evaluasi Model:** Panel kanan menampilkan statistik ringkas (`Mean`, `Median`, `Std Dev`, `Min`, `Max`) serta metrik uji pada *testing set* (`30%` data) berupa $R^2$, $\text{RMSE}$ (`Mg/ha`), dan korelasi Pearson ($r$).
* **Diagnostik Visual:** Grafik *scatter* *Observed vs Predicted AGBD* menunjukkan pola hubungan antara nilai observasi GEDI dan prediksi Random Forest beserta garis tren linier, sedangkan grafik *Top 10 Predictors* memperlihatkan kontribusi relatif masing-masing *band* *Satellite Embedding* terhadap model.

*(Lengkapi bagian ini dengan nilai metrik aktual dan interpretasi spesifik setelah kamu menjalankan skrip di GEE Code Editor.)*

---

## 7. Keterbatasan dan Rencana Pengembangan

### Keterbatasan

* **Perbedaan Resolusi & Konversi Vektor:** *Masking* awal hutan menggunakan MODIS (`MCD12Q1`) yang kemudian dikonversi menjadi poligon vektor (`reduceToVectors`), sedangkan *embedding* di-*resample* mengikuti proyeksi dan skala nominal GEDI (`~1,000 m`). Perbedaan skala spasial ini dapat memengaruhi batas tepi hutan dan variasi lokal biomassa.
* **Beban Komputasi pada Wilayah Luas:** Kalimantan Timur memiliki cakupan hutan yang luas sehingga operasi `reduceToVectors`, `stack.sample` (`numPixels: 10000`), dan `reduceRegion` berpotensi lambat atau memicu batas memori/waktu GEE jika parameter `tileScale` atau `maxPixels` kurang sesuai.
* **Belum Menyertakan Ekspor Raster Otomatis:** Skrip saat ini berfokus pada visualisasi peta, evaluasi model, dan antarmuka UI interaktif, serta belum menyertakan blok `Export.image.toDrive` atau `Export.table.toDrive`.

### Rencana Pengembangan

* Menambahkan opsi ekspor peta estimasi AGBD (`GeoTIFF`) dan tabel evaluasi/statistik ke Google Drive.
* Menambahkan *dropdown* pemilihan wilayah atau tahun (jika dataset tersedia) serta optimasi parameter *sampling* dan *tileScale*.
* Mengonversi estimasi AGBD (`Mg/ha`) menjadi estimasi stok karbon hutan sebagai informasi tambahan pada panel ringkasan.

---

## 8. Kesimpulan

Aplikasi GEE **Forest Aboveground Biomass Density (AGBD) — East Kalimantan (2020)** mengintegrasikan batas wilayah administrasi Kalimantan Timur, *masking* hutan berbasis MODIS MCD12Q1, data referensi GEDI L4B, dan fitur *Google Satellite Embedding V1* ke dalam model regresi **Random Forest** dengan antarmuka interaktif dua panel. Melalui *layer control*, *opacity slider*, *Pixel Inspector*, serta visualisasi metrik dan grafik evaluasi, pengguna dapat mengeksplorasi sebaran biomassa hutan dan performa model secara langsung di peramban.

---

## 9. Referensi

* Gorelick, N., Hancher, M., Dixon, M., Ilyushchenko, S., Thau, D., & Moore, R. (2017). Google Earth Engine: Planetary-scale geospatial analysis for everyone. *Remote Sensing of Environment*, 202, 18–27.
* Friedl, M., & Sulla-Menashe, D. (2022). *MODIS/Terra+Aqua Land Cover Type Yearly L3 Global 500m SIN Grid V061* [Dataset]. NASA EOSDIS Land Processes Distributed Active Archive Center.
* Dubayah, R., et al. (2022). *GEDI L4B Gridded Aboveground Biomass Density, Version 2* [Dataset]. ORNL DAAC.
* Food and Agriculture Organization of the United Nations (FAO). *GAUL: Global Administrative Unit Layers 2015, Level 1* [Dataset].
* Google Earth Engine Data Catalog. *Google Satellite Embedding V1 Annual* (`GOOGLE/SATELLITE_EMBEDDING/V1/ANNUAL`).
