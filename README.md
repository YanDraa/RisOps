<div align="center">

# 📊 RisOp — Proyek Operasi Riset (Sains Data, ITSB)

**Optimalisasi Operasional Pusat Distribusi dan Logistik: Teori Antrian, *Shortest Path*, dan *Maximum Flow***

[![GitHub Repo](https://img.shields.io/badge/GitHub-YanDraa%2FRisOps-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YanDraa/RisOps)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Google%20Colab-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://colab.research.google.com/)
[![R Markdown](https://img.shields.io/badge/R%20Markdown-PDF%20Report-276DC3?style=for-the-badge&logo=r&logoColor=white)](laporan_operasi_riset.Rmd)
[![Laporan PDF](https://img.shields.io/badge/Laporan-PDF%20(48%20halaman)-D32F2F?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](laporan_operasi_riset.pdf)
[![OpenStreetMap](https://img.shields.io/badge/Data-OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org/)

<br/>

**[📄 Laporan Akhir (PDF)](laporan_operasi_riset.pdf)** · **[🌐 Repositori GitHub](https://github.com/YanDraa/RisOps)** · **[📂 Notebook](src/)** · **[📈 Output](output/)** · **[🔍 Cara Menjalankan](#️-cara-menjalankan-ulang)**

</div>

---

> **Catatan Kejujuran Akademik:** Proyek ini terdiri dari **Fase 1** (dataset dasar soal) dan **Fase 2** (validasi mandiri berbasis **data sekunder terbuka** dari **Zenodo `18159579`** dan **OpenStreetMap** via `osmnx`, tanpa data fiktif). Penggunaan data sekunder sebagai pengganti observasi lapangan primer telah dikonfirmasi dan disetujui dosen. Seluruh perhitungan dieksekusi ulang dari nol agar dapat diverifikasi silang dengan perhitungan manual di laporan.

## 🧭 Navigasi Cepat

- [Tentang Proyek](#-tentang-proyek)
- [Ringkasan Hasil Utama](#-ringkasan-hasil-utama)
- [Pratinjau Visualisasi](#️-pratinjau-visualisasi)
- [Struktur Repositori](#-struktur-repositori)
- [Cara Menjalankan Ulang](#️-cara-menjalankan-ulang)
- [Snapshot Beku OpenStreetMap](#-snapshot-beku-openstreetmap)
- [Keterbatasan Data](#-keterbatasan-data)
- [Integritas Akademik & Sumber Data](#-integritas-akademik--sumber-data)

---

## 🎓 Tentang Proyek

Tugas mata kuliah **Operasi Riset** (Program Studi Sains Data, Institut Teknologi Sains Bandung) dengan studi kasus **Optimalisasi Operasional Pusat Distribusi dan Logistik**. Tiga persoalan diselesaikan dengan tiga metode:

| # | Persoalan | Metode | Dataset Dasar (Fase 1) | Validasi Mandiri (Fase 2) |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Antrean di area penerimaan barang | **Teori Antrian** M/M/1 vs M/M/2 (termasuk kontrol M/G/1 dan skenario *tandem*) | Parameter soal: λ = 12/jam, μ = 15/jam | Kasir *Payment* **Lawson Binus Syahdan** (Zenodo 18159579) |
| 2 | Rute distribusi tercepat | ***Shortest Path*** — Algoritma **Dijkstra** | Jaringan dua arah 6 simpul (`A`–`F`), 10 sisi | Validasi topologi jaringan jalan perkotaan **OpenStreetMap Kota Bekasi** (Ruko Bintang Metropol → Stasiun Bekasi; non-logistik) |
| 3 | Kapasitas aliran distribusi | ***Maximum Flow*** — **Edmonds-Karp** | Jaringan berarah `S`–`T`, 9 jalur | Validasi kapasitas jaringan jalan perkotaan **OSM Bekasi** (non-logistik) |

Setiap metode dikerjakan dalam notebook Python (kompatibel Google Colab), lalu hasilnya dirangkai ke laporan PDF lewat R Markdown.

---

## 🎯 Ringkasan Hasil Utama

| Metode | Kasus Dasar PDF (Fase 1) | Validasi Mandiri & *What-If* (Fase 2) |
| :--- | :--- | :--- |
| **⏳ Teori Antrian** | **M/M/1 vs M/M/2** (λ = 12/jam, μ = 15/jam): ρ turun dari 80% ke 40%, waktu tunggu $W_q$ turun **95,24%** (`16,00` → `0,76` menit). | **Lawson Binus Syahdan** (*n* = 100): empiris **11,55 mnt** vs M/M/1 **0,66 mnt** vs M/M/2 **0,04 mnt**. Pada lonjakan **+100%**, M/M/2 memangkas $W_q$ sebesar **94,4%** (`3,21` → `0,18` mnt). |
| **🗺️ *Shortest Path*** | **Dijkstra** `A` → `F`: rute optimal **`A → C → B → E → F`** sepanjang **13 km** (4 segmen). | **OSM Bekasi**: **3,1655 km** (35 simpul, **2.418** iterasi) pada kondisi normal vs **3,6259 km** (**2.693** iterasi, **+14,55%**) saat satu segmen Jl. K.H. Muchtar Tabrani (± 456 m) ditutup. |
| **🚰 *Maximum Flow*** | **Edmonds-Karp** `S` → `T`: aliran maksimum **18 unit/hari**; *bottleneck* di `S → A` dan `S → B` (*minimum cut* `10 + 8`). | **OSM Bekasi**: aliran maksimum **250 kend/jam** (tertahan di segmen akhir `living_street` menuju Stasiun Bekasi) vs **125 kend/jam** bila kapasitas *bottleneck* turun 50%. Gerbang arteri `node 5521643584` berkapasitas **800 kend/jam**. |

**Mengapa empiris Lawson (11,55 mnt) jauh di atas M/M/1 (0,66 mnt)?** Selisih ini bukan akibat penyimpangan antarkedatangan (kedatangan selaras eksponensial), melainkan akibat (1) beban kerja *Meals Corner* dan *Coffee Corner* yang berbagi petugas dengan kasir, serta (2) lonjakan kedatangan non-stasioner pada jam sibuk 13.00–14.59. Analisis pendukung: autokorelasi, *Batch Means*, uji KS, uji Chi-kuadrat, kontrol M/G/1 (Pollaczek–Khinchine), dan skenario *tandem* tersedia di laporan.

---

## 🖼️ Pratinjau Visualisasi

Klik judul untuk membuka atau menutup gambar. Peta BAB IV dan V memakai *basemap* **`Esri.WorldTopoMap`**.

<details>
<summary><b>1. Teori Antrian — Validasi Lawson Binus Syahdan & Skenario What-If</b></summary>
<br/>
<p align="center">
  <img src="output/02_hasil_mandiri/bab3_antrean/grafik_validasi_antrean_lawson.png" alt="Validasi Antrean Lawson" width="90%"/>
  <br/>
  <img src="output/02_hasil_mandiri/bab3_antrean/grafik_whatif_antrean_lawson.png" alt="What-If Antrean Lawson" width="90%"/>
</p>
</details>

<details>
<summary><b>2. Shortest Path — Peta Rute & Cabang Skenario Dijkstra (Jaringan Jalan Perkotaan Bekasi)</b></summary>
<br/>
<p align="center">
  <img src="output/02_hasil_mandiri/bab4_shortest_path/peta_shortest_path.png" alt="Peta Shortest Path Bekasi" width="90%"/>
  <br/>
  <img src="output/02_hasil_mandiri/bab4_shortest_path/peta_shortest_path_cabang.png" alt="Peta Cabang Skenario Shortest Path Bekasi" width="90%"/>
</p>
</details>

<details>
<summary><b>3. Maximum Flow — Peta Aliran, Bottleneck & Cabang Multi-Sink Edmonds-Karp (Bekasi)</b></summary>
<br/>
<p align="center">
  <img src="output/02_hasil_mandiri/bab5_max_flow/peta_max_flow.png" alt="Peta Maximum Flow Bekasi" width="90%"/>
  <br/>
  <img src="output/02_hasil_mandiri/bab5_max_flow/peta_max_flow_cabang.png" alt="Peta Cabang Multi-Sink Maximum Flow Bekasi" width="90%"/>
</p>
</details>

<details>
<summary><b>4. Dataset Dasar PDF — Antrean, Shortest Path, dan Maximum Flow</b></summary>
<br/>
<p align="center">
  <img src="output/01_hasil_pdf/grafik_antrean_pdf.png" alt="Antrean M/M/1 vs M/M/2" width="80%"/>
  <br/>
  <img src="output/01_hasil_pdf/jaringan_shortest_path_pdf.png" alt="Jaringan Shortest Path" width="80%"/>
  <br/>
  <img src="output/01_hasil_pdf/jaringan_max_flow_pdf.png" alt="Jaringan Maximum Flow" width="80%"/>
</p>
</details>

<details>
<summary><b>5. Dokumentasi Titik Akhir Stasiun Bekasi (24 Desember 2026 — Konteks Lokasi Bagian I.1)</b></summary>
<br/>
<p align="center">
  <img src="data/02_data_mandiri/dokumentasi_stasiun/stasiun_bekasi_akses_20261224.jpg" alt="Akses Living Street Stasiun Bekasi" width="42%"/>
  &nbsp;
  <img src="data/02_data_mandiri/dokumentasi_stasiun/stasiun_bekasi_sisi_rel_20261224.jpg" alt="Sisi Rel Stasiun Bekasi" width="42%"/>
</p>
<p align="center"><i>Catatan: Pelat nomor kendaraan &amp; stiker disamarkan, metadata EXIF dihapus, dan foto mentah <code>TimePhoto_*.jpg</code> diabaikan oleh <code>.gitignore</code>.</i></p>
</details>

---

## 📂 Struktur Repositori

<details>
<summary><b>Klik untuk melihat pohon direktori</b></summary>

```text
RisOps/
├── data/
│   ├── 01_dataset_pdf/                     # Dataset dasar dari soal PDF
│   │   ├── bab3_antrean/parameter_antrean_pdf.csv
│   │   ├── bab4_shortest_path/jarak_rute_pdf.csv
│   │   └── bab5_max_flow/kapasitas_aliran_pdf.csv
│   └── 02_data_mandiri/                    # Data sekunder validasi mandiri
│       ├── osm_bekasi_drive.graphml        # Snapshot beku graf jalan OSM Kota Bekasi
│       ├── osm_bekasi_snapshot_meta.json   # Metadata snapshot (bbox, filter, timestamp)
│       ├── bab3_antrean/
│       │   ├── antrian_lawson.csv          # 100 pelanggan alur Payment (ekstrak sheet Field Observation Data)
│       │   └── OPERATION SCHEDULING ... LAWSON BINUS SYAHDAN.xlsx   # Sumber asli (Zenodo 18159579)
│       ├── bab4_shortest_path/jarak_rute.csv
│       ├── bab5_max_flow/kapasitas_rute.csv
│       └── dokumentasi_stasiun/            # Foto lokasi titik akhir bersih (pelat disamarkan, tanpa EXIF)
│           ├── stasiun_bekasi_akses_20261224.jpg
│           └── stasiun_bekasi_sisi_rel_20261224.jpg
├── src/
│   ├── kasus_pdf/                          # Notebook Fase 1 (siap Colab)
│   │   ├── 01_queueing_theory.ipynb
│   │   ├── 02_shortest_path.ipynb
│   │   └── 03_max_flow.ipynb
│   └── validasi_mandiri/                   # Notebook Fase 2 (siap Colab, offline-first)
│       ├── 01_validasi_antrean.ipynb
│       ├── 02_validasi_shortest_path.ipynb
│       └── 03_validasi_max_flow.ipynb
├── output/
│   ├── 01_hasil_pdf/                       # Tabel CSV dan grafik PNG Fase 1
│   └── 02_hasil_mandiri/                   # Tabel CSV dan grafik/peta PNG Fase 2
│       ├── bab3_antrean/
│       ├── bab4_shortest_path/             # Termasuk peta_shortest_path_cabang.png & perbandingan_cabang_shortest_path_bekasi.csv
│       └── bab5_max_flow/                  # Termasuk peta_max_flow_cabang.png & ringkasan_cabang_max_flow_bekasi.csv
├── laporan_operasi_riset.Rmd               # Sumber laporan akhir (R Markdown)
├── laporan_operasi_riset.pdf               # Hasil kompilasi laporan akhir (PDF)
├── logoITSB.png                            # Logo institusi untuk halaman sampul
├── .gitignore                              # Aturan pengecualian berkas sementara, panduan internal, & foto mentah TimePhoto_*.jpg
└── README.md                               # Dokumentasi repositori (berkas ini)
```

</details>

Alur data: `data/` (masukan) → `src/` (notebook menghitung) → `output/` (CSV dan PNG) → `laporan_operasi_riset.Rmd` (membaca `data/` dan `output/`, lalu dikompilasi menjadi PDF).

---

## ⚙️ Cara Menjalankan Ulang

### 1. Notebook Python (lokal atau Google Colab)

Instal dependensi:

```bash
pip install pandas numpy matplotlib networkx osmnx requests contextily scipy openpyxl
```

Jalankan notebook berurutan:

- **Fase 1 (`src/kasus_pdf/`):** `01_queueing_theory.ipynb` → `02_shortest_path.ipynb` → `03_max_flow.ipynb`
- **Fase 2 (`src/validasi_mandiri/`):** `01_validasi_antrean.ipynb` → `02_validasi_shortest_path.ipynb` → `03_validasi_max_flow.ipynb`

> **Reprodusibilitas offline-first:** Notebook `02` dan `03` secara bawaan (`FORCE_REFRESH_OSM = False`) memuat snapshot lokal [`osm_bekasi_drive.graphml`](data/02_data_mandiri/osm_bekasi_drive.graphml) beserta metadata [`osm_bekasi_snapshot_meta.json`](data/02_data_mandiri/osm_bekasi_snapshot_meta.json), sehingga hasil tidak berubah walau peta OSM di server diedit orang lain. Koneksi internet hanya dibutuhkan untuk memuat *tile basemap* `Esri.WorldTopoMap` pada peta, atau bila Anda sengaja mengunduh ulang graf (`FORCE_REFRESH_OSM = True`).

### 2. Kompilasi Laporan Akhir (`laporan_operasi_riset.pdf`)

1. Buka [`laporan_operasi_riset.Rmd`](laporan_operasi_riset.Rmd) di **RStudio**.
2. Pasang paket R bila belum ada:
   ```r
   install.packages(c("knitr", "readr", "kableExtra", "readxl", "rmarkdown", "tinytex"))
   tinytex::install_tinytex()   # bila belum ada distribusi LaTeX
   ```
3. Klik **Knit to PDF** (output: `pdf_document`, A4, margin 2,5 cm, teks 11 pt, judul BAB 14 pt, subbab 12 pt, halaman baru per BAB, tanpa pemenggalan kata otomatis).

Laporan membaca langsung CSV dan PNG dari `data/` dan `output/`, jadi seluruh angka di tabel mengikuti berkas keluaran notebook. Logo `logoITSB.png` diunduh otomatis bila belum ada; jika gagal, kompilasi tetap berjalan.

---

## 🧊 Snapshot Beku OpenStreetMap

Agar hasil Bab IV dan V dapat diulang persis, graf jalan dibekukan pada satu waktu pengambilan:

| Parameter | Nilai |
| :--- | :--- |
| Server Overpass | `https://maps.mail.ru/osm/tools/overpass/api` |
| `overpass_date_filter` | `2026-12-23T09:54:25Z` |
| `timestamp_osm_base` | `2026-12-23T10:31:21Z` |
| Pusat area / radius | `(-6.22530435, 107.00134385)`, `dist = 2400` m |
| `bbox` (barat, selatan, timur, utara) | `(106.97963213, -6.24688804, 107.02305557, -6.20372066)` |
| `network_type` / `simplify` | `"drive"` / `True` |
| Titik asal | `(-6.2143944, 107.0039441)` → `node 7702090877` (Jalan Bintang Raya, Bekasi) |
| Titik tujuan | `(-6.2362143, 106.9987436)` → `node 3469731315` (Stasiun Bekasi) |
| Ukuran graf | **5.914** simpul · **15.163** baris *MultiDiGraph* · **15.083** ruas berarah (`G_sp`/`G_cap`) |

Filter tag `highway` bawaan `osmnx` untuk `"drive"` dan seluruh parameter lain tersimpan di [`osm_bekasi_snapshot_meta.json`](data/02_data_mandiri/osm_bekasi_snapshot_meta.json).

---

## ⚠️ Keterbatasan Data

Keterbatasan berikut dicatat terbuka di laporan agar klaim tetap sebanding dengan bukti:

- **Lawson:** tanggal pengamatan dan jumlah petugas aktif tidak tercantum di sumber. Jendela 17.00–17.59 terpotong pada pelanggan ke-100, dan terdapat 18 kejadian layanan *Payment* yang tumpang tindih.
- **OSM Bekasi:** hanya **1.182 ruas (7,80%)** yang memiliki tag `lanes` asli; **13.981 ruas (92,20%)** memakai jumlah lajur bawaan berdasarkan kelas `highway`. Kapasitas per lajur adalah asumsi teknis berdasarkan kerangka MKJI 1997 / PKJI 2023, bukan hasil pengukuran lapangan.
- Tidak ada data `maxspeed`, fase APILL, rasio V/C, aturan pembatasan akses kendaraan, perlintasan rel, maupun tarif biaya.
- Stasiun Bekasi adalah akses penumpang publik bertipe `living_street`, **bukan** dermaga logistik. Jaringan OSM Bekasi dipakai semata-mata sebagai **validasi topologi dan kapasitas jaringan jalan perkotaan** (bukan operasi armada kargo maupun gudang logistik).
- Dokumentasi foto titik akhir di `data/02_data_mandiri/dokumentasi_stasiun/` hanya berfungsi sebagai konteks lokasi (`Bagian I.1`), bukan observasi antrean 30 kejadian (`Bagian I.2`), sedangkan foto mentah `TimePhoto_*.jpg` dikecualikan melalui `.gitignore`.
- Lawson (Jakarta Barat) dan jaringan OSM Bekasi adalah entitas terpisah, jadi keterpaduan ketiga metode hanya berlaku secara konseptual pada kasus dasar.

---

## 📚 Integritas Akademik & Sumber Data

- **Repositori resmi:** [`https://github.com/YanDraa/RisOps`](https://github.com/YanDraa/RisOps)
- **Data antrean Lawson Binus Syahdan:** *Operation Scheduling with Customer Traffic Analysis to Improve Service Efficiency at Lawson Binus Syahdan* — [Zenodo 18159579](https://zenodo.org/records/18159579) ([DOI: 10.5281/zenodo.18159579](https://doi.org/10.5281/zenodo.18159579), lisensi `CC-BY-4.0`). Hanya sheet `Field Observation Data` yang dipakai; hasil simulasi Arena dan uji-t bawaan Excel tidak digunakan, semuanya dihitung ulang. Identitas anggota kelompok pembuat dataset pada sheet `Group Members` **tidak** disalin ke repositori ini demi privasi.
- **Data jaringan jalan Kota Bekasi:** kontributor [OpenStreetMap](https://www.openstreetmap.org) (lisensi ODbL), diekstrak dengan pustaka `osmnx` dan dirender dengan *basemap* `Esri.WorldTopoMap`. `CartoDB.Positron` kini mewajibkan *API key*, dan `tile.openstreetmap.org` memblokir *User-Agent* bawaan `contextily` (`403`), sehingga dipilih `Esri.WorldTopoMap`.
- **Berkas mentah tidak diubah:** CSV/XLSX sumber memakai desimal titik `.`; format desimal koma dan pemisah ribuan titik hanya diterapkan pada tampilan laporan.
- **Deklarasi penggunaan AI:** Alat bantu AI yang dipakai (Google Antigravity IDE, Gemini, dan Claude) untuk pencarian kandidat data, pemahaman konsep, *debugging*, perapian tata letak, dan pemeriksaan bahasa. Seleksi dataset, asumsi kapasitas, perhitungan manual, dan kesimpulan dikerjakan sendiri. Formulir lengkap ada di Lampiran B laporan, sesuai Permendikbudristek No. 39 Tahun 2021.

---

<div align="center">

**Disusun oleh:** Fityanandra Athar Adyaksa (`52250059`)  
Program Studi **Sains Data** · **Institut Teknologi Sains Bandung (ITSB)** · 2026

</div>
