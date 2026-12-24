# Panduan & Instruksi Eksekusi Revisi Final — `RisOps`

> **Mode Eksekusi:** *Zero-Question Mode*. Jangan ajukan pertanyaan klarifikasi. Seluruh keputusan teknis, nama berkas, *node ID*, koordinat sensor privasi, tata letak visual, dan aturan verifikasi telah ditetapkan secara final di bawah ini. Eksekusi seluruh langkah langsung sampai selesai, tampilkan ringkasan hasil verifikasi, dan **JANGAN jalankan `git push`**.

---

## 1. Ringkasan Keputusan & Ruang Lingkup

| Komponen | Keputusan Final |
| :--- | :--- |
| **Koridor Studi** | Tetap **Ruko Bintang Metropol (`7702090877`) → Stasiun Bekasi (`3469731315`)** (tidak pindah ke Tanjung Priok, DC Logos, Lawson Jakarta Barat, maupun ITSB). |
| **Framing Domain** | Validasi algoritmis **jaringan jalan perkotaan** (lokal, kolektor, arteri, `living_street`). **Tanpa klaim operasional logistik/distribusi kargo** pada bagian validasi Bekasi. Konteks logistik tetap hanya pada **studi kasus dasar PDF (Bagian C)**. |
| **Shortest Path** | Pertahankan Dijkstra (*baseline* `3,1655 km`, 35 simpul, 2.418 iterasi). Tambahkan **peta cabang 2×2** untuk membandingkan 5 skenario independen (bukan pemecahan 1 trip) + catatan metodologis belokan di `Jalan Perjuangan`. |
| **Maximum Flow** | Pertahankan Edmonds-Karp (*sink* tunggal `250 kend/jam`, *what-if* `-50%` = `125 kend/jam`, gerbang arteri `800 kend/jam`, *multi-sink* kolektor `1.400 kend/jam`). Tambahkan **peta cabang & *multi-sink* 2×2** beserta grafik perbandingan Tabel 25. |
| **Dokumentasi Foto** | Gunakan `TimePhoto_20261224_114333.jpg` dan `TimePhoto_20261224_114336.jpg` sebagai bukti konteks lokasi titik akhir (Bagian I.1, **bukan** bukti observasi antrean 30 kejadian Bagian I.2). Wajib rotasi tegak, sensor pelat nomor `B 1953 FMJ`, dan hapus metadata EXIF mentah. |
| **Snapshot Data** | Offline-first (`FORCE_REFRESH_OSM = False`). Gunakan `data/02_data_mandiri/osm_bekasi_drive.graphml` (**5.914 simpul, 15.163 baris MultiDiGraph, 15.083 ruas berarah**). |

---

## 2. Hal yang SUDAH BENAR (Wajib Dipertahankan)

Jangan mengubah atau merusak elemen berikut:
- **YAML `laporan_operasi_riset.Rmd`:** Ukuran A4, margin `2.5 cm` semua sisi, `fontsize: 11pt`, `\usepackage{caption}`, caption tabel di atas (`position=top`), caption gambar di bawah (`position=bottom`), `\usepackage[none]{hyphenat}`.
- **Label `Sumber:`:** Hook `sumber_fig` dan argumen `sumber=` pada `rapikan_tabel()`.
- **Snapshot OSM:** `data/02_data_mandiri/osm_bekasi_drive.graphml` & `osm_bekasi_snapshot_meta.json`.
- **Blok 9 Maximum Flow:** Sudah benar (`900, 250`; angka `450` hanya untuk kondisi setelah koreksi dua arah).
- **Lampiran A:** `rho_u`, `Peluang_Tanpa_Tunggu_Persen`, filter `exact=True` pada `uji_sp()`.
- **Lampiran B / Tabel 30:** Deklarasi penggunaan AI (`Google Antigravity IDE, Gemini, dan Claude` + Permendikbudristek No. 39 Tahun 2021).
- **Aturan `.gitignore` yang ada:** `.Rhistory`, `.RData`, `.Rproj.user/`, `*.aux`, `*.toc`, `*.lot`, `*.lof`, `*.out`, `*.synctex.gz`, `__pycache__/`, `.ipynb_checkpoints/`, `tmp_audit/`.
- **Kasus Dasar PDF & Analisis Tambahan:** BAB III.A, IV.A, V.A, M/G/1, uji KS, Chi-kuadrat, *Batch Means*, sistem tandem, Tabel 17–18, dan Tabel 24–25.

---

## 3. Aturan Wajib Eksekusi

1. **Jangan** mengubah angka mentah pada berkas `.csv` atau `.xlsx` yang sudah ada (tetap gunakan titik `.` sebagai pemisah desimal).
2. **Jangan** menghapus `data/02_data_mandiri/osm_bekasi_drive.graphml` dan selalu jalankan notebook dengan `FORCE_REFRESH_OSM = False`.
3. **Jangan** meninggalkan penanda `[PERLU DATA]` atau *placeholder* kosong di `.Rmd`.
4. Gunakan **bahasa Indonesia baku (EYD V)**, tanpa pemenggalan kata otomatis, dan format angka tampilan Indonesia (koma `,` desimal, titik `.` ribuan).
5. Nama berkas laporan tetap `laporan_operasi_riset.Rmd` dan `laporan_operasi_riset.pdf`.
6. Repositori acuan: `https://github.com/YanDraa/RisOps`.

---

## 4. Daftar Tugas Eksekusi

### TUGAS 1 — Perbaiki Encoding `README.md` & `.gitignore`
1. `README.md` saat ini tersimpan dalam **UTF-16 LE BOM** (`0xFF 0xFE`). Baca dengan `encoding="utf-16"`, lalu tulis ulang sebagai **UTF-8 tanpa BOM** (`encoding="utf-8"`, bukan `utf-8-sig`). Verifikasi 3 byte pertama bukan `b'\xff\xfe'` dan bukan `b'\xef\xbb\xbf'`.
2. Di `.gitignore`, tambahkan baris `TimePhoto_*.jpg` agar foto mentah di *root* (yang memuat pelat nomor kendaraan) tidak pernah ikut *commit* atau *push* ke GitHub publik.

---

### TUGAS 2 — Peta Cabang Multi-Skenario *Shortest Path*
Di `src/validasi_mandiri/02_validasi_shortest_path.ipynb`, tambahkan **1 sel kode baru setelah Cell 8**, lalu eksekusi dengan graf lokal (`FORCE_REFRESH_OSM = False`) untuk menghasilkan:

1. **Gambar:** `output/02_hasil_mandiri/bab4_shortest_path/peta_shortest_path_cabang.png`
   - Spesifikasi: `figsize=(15.0, 10.5)`, `dpi=220`, `facecolor="white"`, `bbox_inches="tight"` (target `< 3,5 MB`).
   - Basemap: `Esri.WorldTopoMap` (`alpha=0.55`, fallback `Esri.WorldGrayCanvas`).
   - Judul utama: `"Perbandingan Cabang Skenario Shortest Path Dijkstra (5 Run Independen, Bukan Pemecahan 1 Trip)"`.
   - Tata letak **panel 2×2 terpisah**:
     - **Panel (0,0):** *Baseline* Normal (`7702090877 -> 3469731315`, biru `#1d4ed8`, **3,1655 km**, 35 simpul).
     - **Panel (0,1):** *What-If* Tutup 1 Segmen `Jl. K.H. Muchtar Tabrani` 455,8 m (merah `#dc2626`, **3,6259 km**, `+14,55%`, 42 simpul; *baseline* abu-abu `#64748b` putus-putus).
     - **Panel (1,0):** Tutup Penuh Koridor `Jalan Kyai Haji Muchtar Tabrani` (`exact=True`, ungu `#7c3aed`, **5,7391 km**, `+81,30%`, via `Jl. Marinir Raya–Jl. Bhakti Jaya Raya–Jl. Raya Rawa Bugel`; *baseline* tipis abu-abu).
     - **Panel (1,1):** 2 Alternatif Penutupan Lain: Tutup `Jalan Bulevar Selatan` (`exact=True`, teal `#0f766e`, **3,8078 km**, `+20,29%`) dan Tutup `Jalan Pintu Air` (`exact=True`, oranye `#ea580c`, **3,3282 km**, `+5,14%` via `Jl. Pintu Air Raya`; *baseline* tipis abu-abu).
   - Setiap panel memuat penanda `Asal` (`7702090877`), `Tujuan` (`3469731315`), legenda ringkas, serta judul panel dengan jarak dan persentase selisih.

2. **CSV Baru (jangan timpa CSV lama):** `output/02_hasil_mandiri/bab4_shortest_path/perbandingan_cabang_shortest_path_bekasi.csv`
   - Kolom: `Skenario,Jumlah_Simpul,Total_Jarak_km,Selisih_km,Selisih_Persen,Urutan_Koridor`
   - Isi 5 skenario di atas dan cetak juga verifikasi `exact=True` tutup ganda `Jalan Pintu Air` + `Jalan Pintu Air Raya` = `None` (terputus).

---

### TUGAS 3 — Peta Cabang & *Multi-Sink* *Maximum Flow*
Di `src/validasi_mandiri/03_validasi_max_flow.ipynb`, tambahkan **1 sel kode baru setelah Cell 8**, lalu eksekusi dengan graf lokal (`FORCE_REFRESH_OSM = False`) menggunakan logika `build_cap()` dari Lampiran A `laporan_operasi_riset.Rmd` dan `SINK_ARTERI = (5521643584, 3254707310, 6316614675)`:

1. **Gambar:** `output/02_hasil_mandiri/bab5_max_flow/peta_max_flow_cabang.png`
   - Spesifikasi: `figsize=(15.0, 10.5)`, `dpi=220`, `facecolor="white"`, `bbox_inches="tight"`.
   - Basemap: `Esri.WorldTopoMap`.
   - Judul utama: `"Perbandingan Cabang Aliran & Multi-Sink Maximum Flow Edmonds-Karp (Batas Atas Graf Statis OSM)"`.
   - Tata letak **panel 2×2**:
     - **Panel (0,0):** *Sink* Tunggal Stasiun Bekasi `7702090877 -> 3469731315` (Skenario Mentah/Baseline: **250 kend/jam**, 1 jalur aktif 33 segmen; tandai merah ruas *min-cut* `5521643584 -> 3469731315`).
     - **Panel (0,1):** Cabang Pengumpan Paralel ke Gerbang Arteri `7702090877 -> 5521643584` (koreksi 2-arah: **800 kend/jam**; gambar seluruh ruas `flow > 0`, ketebalan garis proporsional aliran, beri label `Gerbang 5521643584`).
     - **Panel (1,0):** *Multi-Sink* Kolektor `10019434469 -> {5521643584, 3254707310, 6316614675}` via *super-sink* sementara (koreksi 2-arah: **1.400 kend/jam**; cantumkan catatan pembanding mentah `2.800 kend/jam` di subtitle panel). Tandai ketiga simpul *sink* arteri.
     - **Panel (1,1):** Grafik batang berkelompok perbandingan 5 pasangan simpul Tabel 25 (`(a) Sink Tunggal`, `(b) Gerbang`, `(c) Koridor`, `(d) Multi-Asal`, `(e) Multi-Kor`) untuk 4 skenario: `Sken. 1 (Mentah)`, `Sken. 2 (Koreksi 2-arah)`, `Sken. 6 (APILL 0,50)`, dan `Sken. 7 (Res. 2-lajur)`. Beri label angka di atas tiap batang.

2. **CSV Baru (jangan timpa CSV lama):** `output/02_hasil_mandiri/bab5_max_flow/ringkasan_cabang_max_flow_bekasi.csv`
   - Kolom: pasangan simpul, skenario, nilai aliran maksimum (`kend/jam`), dan jumlah ruas aktif (`flow > 0`). Pastikan cocok dengan Tabel 25.

---

### TUGAS 4 — Sanitasi Privasi & Persiapan 2 Foto Stasiun Bekasi
Buat direktori `data/02_data_mandiri/dokumentasi_stasiun/`. Olah dengan Python `PIL` (`Image`, `ImageOps`, `ImageFilter`):

1. **`TimePhoto_20261224_114333.jpg`** → `data/02_data_mandiri/dokumentasi_stasiun/stasiun_bekasi_akses_20261224.jpg`
   - Terapkan `ImageOps.exif_transpose(im)` agar tegak portrait `2448 × 3264`.
   - Blur kuat (`GaussianBlur(radius=45)`, ulangi 2×) kotak pelat nomor **`B 1953 FMJ`** pada piksel `(0, 2611, 379, 2937)` (fraksi `[0.00*W, 0.80*H, 0.155*W, 0.90*H]`), serta blur ringan stiker bengkel/nomor WA di kaca belakang SUV `(0, 2450, 140, 2530)`.
   - Resize ke maks lebar `1200 px` (`1200 × 1600`), simpan tanpa metadata EXIF (`exif=b""`, `quality=85`, `optimize=True`).

2. **`TimePhoto_20261224_114336.jpg`** → `data/02_data_mandiri/dokumentasi_stasiun/stasiun_bekasi_sisi_rel_20261224.jpg`
   - Terapkan `ImageOps.exif_transpose(im)` agar tegak portrait `2448 × 3264`.
   - Tidak ada pelat nomor terbaca; blur ringan opsional hanya bila ada wajah jelas terlihat.
   - Resize ke maks lebar `1200 px` (`1200 × 1600`), simpan tanpa metadata EXIF (`exif=b""`, `quality=85`, `optimize=True`).

3. Verifikasi `TimePhoto_20261224_*.jpg` terabaikan oleh `.gitignore`.

---

### TUGAS 5 — Pembaruan Narasi, Gambar, & Penomoran `laporan_operasi_riset.Rmd`

1. **Hapus Klaim Logistik pada Validasi Sekunder Bekasi:**
   - **Ringkasan Eksekutif:** Tegaskan OSM Bekasi sebagai validasi algoritmis **jaringan jalan perkotaan** terpisah (bukan operasi logistik, armada kargo, maupun gudang primer).
   - **BAB I.A & BAB I.D poin 3:** Tegaskan koridor `Ruko Bintang Metropol -> Stasiun Bekasi` adalah uji algoritmis topologi jalan perkotaan.
   - **BAB VI.B:** Biarkan konteks *Pusat Distribusi dan Logistik* khusus pada **studi kasus dasar PDF (Bagian C)**.

2. **Catatan Belokan Pertigaan `Jalan Perjuangan` (BAB IV.B):**
   Tambahkan paragraf ringkas tepat setelah bahasan rute *baseline* (`3,1655 km`) yang menjelaskan dua alasan teknis mengapa rute berbelok melalui `Jalan Bulevar Selatan` → `Jalan Perjuangan` (tidak lurus seperti kebiasaan harian):
   - Atribut satu arah (`satu_arah = True`) pada sejumlah segmen `Jalan Perjuangan` dan `Jalan Bulevar Selatan` di *snapshot* `jarak_rute.csv` sehingga `DiGraph` hanya memproses lintasan legal sesuai topologi OSM.
   - Fungsi objektif Dijkstra murni meminimalkan jarak geometris (`jarak_km`), belum memuat preferensi pengemudi, kelancaran lajur, maupun tundaan APILL.

3. **Urutan Penomoran Gambar Final (Gambar 1–10):**
   - **Gambar 1–4:** Tidak berubah.
   - **Gambar 5:** `peta-osm-shortest-path` (`peta_shortest_path.png`) — tidak berubah.
   - **Gambar 6 (BARU):** `peta-osm-sp-cabang` (`peta_shortest_path_cabang.png`, `out.width="96%"`, `fig.align="center"`), lengkap dengan `fig.cap`, `sumber_fig`, dan 2–3 kalimat narasi pengantar.
   - **Gambar 7 (sebelumnya Gambar 6):** `grafik-max-flow` (`jaringan_max_flow_pdf.png`) — perbarui seluruh referensi hardcoded `Gambar 6` → `Gambar 7`.
   - **Gambar 8 (sebelumnya Gambar 7):** `peta-osm-max-flow` (`peta_max_flow.png`) — perbarui seluruh referensi hardcoded `Gambar 7` → `Gambar 8`.
   - **Gambar 9 (BARU):** `peta-osm-mf-cabang` (`peta_max_flow_cabang.png`, `out.width="96%"`, `fig.align="center"`), lengkap dengan `fig.cap`, `sumber_fig`, dan 2 kalimat narasi yang mempertahankan pagar asumsi batas atas graf statis jalan kosong (`150–1.600 kend/jam`) tanpa kalibrasi V/C maupun APILL.
   - **Gambar 10 (BARU — Lampiran A):** subbagian `### Dokumentasi Situasi Titik Akhir Stasiun Bekasi (24 Desember 2026)`, chunk `foto-dokumentasi-stasiun` (`fig.show="hold"`, `out.width="44%"`, `fig.align="center"`), menampilkan dua foto bersih berdampingan dengan keterangan pelat nomor telah disamarkan dan batas bukti `Bagian I.1` (**bukan** bukti observasi antrean 30 kejadian `Bagian I.2`).
   - Tambahkan tautan 2 PNG cabang & 2 CSV cabang baru ke daftar berkas di Lampiran A.

4. **Perbarui `README.md` (UTF-8 tanpa BOM):**
   - Tambahkan pratinjau `<details>` untuk `peta_shortest_path_cabang.png`, `peta_max_flow_cabang.png`, dan 2 foto bersih di `data/02_data_mandiri/dokumentasi_stasiun/`.
   - Selaraskan deskripsi koridor Bekasi sebagai **validasi jaringan jalan perkotaan** dan catat bahwa `TimePhoto_*.jpg` mentah diabaikan `.gitignore`.

---

### TUGAS 6 — Kompilasi PDF & Daftar Periksa Audit Akhir
1. Jalankan kompilasi penuh:
   ```bash
   Rscript -e "rmarkdown::render('laporan_operasi_riset.Rmd', output_format='pdf_document')"
   ```
   Pastikan *exit code* `0` tanpa error LaTeX.
2. Verifikasi & tampilkan ringkasan singkat:
   - Total halaman & ukuran MB `laporan_operasi_riset.pdf` (target `< 20 MB`; bila `> 18 MB`, turunkan `dpi` 2 PNG cabang ke `170` atau optimalkan PNG lalu *knit* ulang).
   - Kecocokan angka `perbandingan_cabang_shortest_path_bekasi.csv` dan `ringkasan_cabang_max_flow_bekasi.csv` (dengan Tabel 25).
   - Tidak ada teks `[PERLU DATA]`, `5.895`, `15.119`, `15.039`, `2.407`, `2.682`, maupun `900, 450, 250` di `laporan_operasi_riset.Rmd`.
   - Seluruh **30 tabel** memiliki `sumber=` dan seluruh **10 gambar** memiliki `sumber_fig`; caption tabel di atas, caption gambar di bawah; referensi `Gambar 1`–`Gambar 10` sesuai `\listoffigures`.
   - `README.md` valid UTF-8 tanpa BOM (tampilkan 3 byte pertama + hasil `decode('utf-8')`).
   - `git status --short` dan `git check-ignore TimePhoto_20261224_114333.jpg TimePhoto_20261224_114336.jpg`.
   - Tampilkan daftar berkas yang dibuat/diubah, lalu **BERHENTI tanpa menjalankan `git push`**.

---

## 5. Catatan Terpisah (Di Luar Eksekusi Otomatis Agen)
- **Slide presentasi (Bagian G.3):** Belum ada di arsip dan disiapkan terpisah.
- **Verifikasi manual rujukan:** Cek manual `MKJI 1997`, `PKJI 2023`, `Zenodo 18159579`, `Pirra 2021`, `readr`, dan `kableExtra` sebelum *push* akhir.
- **Cek visual manusia:** Setelah PDF selesai, periksa halaman **Gambar 6, Gambar 9, dan Gambar 10** untuk memastikan kotak buram pelat nomor `B 1953 FMJ` benar-benar rapat dan panel peta terbaca jelas.