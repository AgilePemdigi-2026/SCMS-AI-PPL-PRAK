# SCMS-AI Dinas PUPR Kota Surabaya
> **Smart Infrastructure Monitoring & Dispatch System (SCMS-AI)**  
> Sistem Triage, Validasi AI, dan Prioritisasi Laporan Kerusakan Jalan Berbasis Artificial Intelligence — Dinas Sumber Daya Air dan Bina Marga (DSDABM) Kota Surabaya.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-red?logo=sqlite&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-53%20BDD%20%2B%203%20E2E%20%2B%20453%20unit-success?logo=pytest&logoColor=white)
![Leaflet GIS](https://img.shields.io/badge/Leaflet.js-OpenStreetMap-199900?logo=openstreetmap&logoColor=white)

---

## 👥 Tim Pengembang (Kelompok 7 — Kelas I3)

| Nama Lengkap | Peran & Tanggung Jawab Modul (Sprint 1) |
| :--- | :--- |
| **Rizaldi Rizki Saputra** | Arsitektur Basis Data (10 Tabel PDM & Seeder), Autentikasi Multi-Aktor (`UC-K`), Pelaporan Kerusakan 4 Langkah & AI Pipeline (`UC-A`), serta Penugasan Penilik Jalan & SPK (`UC-G`). |
| **Alfarrel Yuri Ramadhani** | Verifikasi Laporan & Evaluasi Skor Risiko Ambigu (`UC-B`), serta Dashboard Prioritas Infrastruktur & Peta Geospasial GIS (`UC-H`). |

---

## 📋 Latar Belakang & Deskripsi Proyek
**SCMS-AI** dirancang untuk mentransformasi proses penanganan pengaduan kerusakan jalan dan infrastruktur di Kota Surabaya dari yang semula bersifat manual-reaktif menjadi terotomatisasi dan berbasis tingkat risiko (*Risk-Based Triage*).

Sistem ini mengintegrasikan tiga pilar kecerdasan utama:
1. **Computer Vision (YOLOv8, opsional):** Menganalisis bukti foto warga (foto valid yang tidak dikenali AI tidak ditolak, melainkan ditandai "Perlu tinjauan manual" — revisi Sprint 3) serta mengekstraksi rekomendasi kategori kerusakan dan *Severity Score* awal. Secara bawaan berjalan dalam **mode simulasi** (lihat [Mode AI](#-mode-ai)).
2. **Natural Language Processing (Sentence-Transformers, opsional):** Mendeteksi duplikasi laporan secara spasial-semantik dua tingkat (<= 15 m langsung digabung; 15–50 m wajib kemiripan deskripsi), menggabungkan laporan serupa ke tiket *Work Order* aktif, dan menaikkan nilai *Exposure Count* (+1). Bawaan: kemiripan leksikal tanpa model.
3. **Multi-Factor Risk Scoring Engine & GIS (PRD BR-2):** Menghitung skor prioritas penanganan (skala 0–10) di `app/services/risk_scoring.py`:
   $$\text{Risk Score} = \text{clip}\big(0.50\,S + 0.45\ln(E+1) + 0.15\,V + 0.25\,C,\ 0,\ 10\big)$$
   dengan *S* = severity, *E* = jumlah pelapor, *V* = kerentanan lokasi, *C* = kritikalitas kelas jalan. Hasilnya menentukan tingkat prioritas (≥ 8,0 Urgent; 6,0 ≤ skor < 8,0 Tinggi; 4,0 ≤ skor < 6,0 Borderline; < 4,0 Rendah) tanpa target waktu penyelesaian (konsep SLA dihapus atas masukan asisten dosen karena perbaikan jalan melewati birokrasi) dan divisualisasikan pada peta Leaflet.js & OpenStreetMap.

---

## 🚀 Cakupan Fitur Utama (Sprint 1 — 17 Skenario BDD)

1. **UC-K — Login / Autentikasi Pengguna (5 Skenario BDD):**
   * Autentikasi terpadu untuk 4 aktor: **Warga** (via Nomor HP), **Admin**, **Penilik Jalan**, dan **Kepala Bidang** (via Email Instansi).
   * Validasi kredensial salah dan pencegahan pengiriman form kosong.
2. **UC-A — Membuat Laporan Kerusakan 4 Langkah (4 Skenario BDD):**
   * **Step 1 (Capture):** Validasi format berkas (`JPG/PNG`) dan ukuran maksimum ($\le 10\text{ MB}$), serta deteksi objek jalan rusak menggunakan AI Computer Vision.
   * **Step 2 (Location):** Pencarian alamat akurat (*Nominatim Geocoding*), deteksi GPS otomatis, dan penempatan pin peta interaktif.
   * **Step 3 (Detail):** Rekomendasi kategori otomatis dari AI dan validasi deskripsi minimal 10 karakter.
   * **Step 4 (Review & Deduplikasi):** Tinjauan akhir dan penggabungan otomatis (*merge*) jika terdeteksi laporan aktif serupa di titik lokasi yang sama.
3. **UC-B — Memverifikasi Laporan Kerusakan (4 Skenario BDD):**
   * Menampilkan antrean tiket terurut dari *Risk Score* tertinggi ke terendah.
   * Otorisasi persetujuan tiket (`Disetujui`) untuk skor risiko yang jelas.
   * Deteksi otomatis skor risiko *borderline/ambigu* ($4.0 \le \text{Risk Score} < 6.0$; skor 6,0 termasuk skor jelas) dengan opsi **Tugaskan Inspeksi Tambahan** (`Menunggu Inspeksi`, hanya ke Penilik Jalan berstatus *Tersedia*) atau **Lanjutkan Tanpa Inspeksi** disertai pencatatan log audit keputusan manual. Tiket ambigu tidak dapat disetujui lewat tombol *Setujui* maupun Aksi Cepat Dashboard.
   * Keputusan verifikasi hanya untuk tiket `Dilaporkan`; setelah itu tidak dapat diubah dari halaman Verifikasi (penggantian Penilik Jalan dilakukan di halaman Work Order dan tercatat di riwayat).
4. **UC-G — Menugaskan Penilik Jalan (2 Skenario BDD):**
   * Menampilkan lencana **Prioritas Penanganan** (warna sama dengan marker peta, misal merah untuk *Urgent*) dan daftar Penilik Jalan yang tersedia sesuai wilayah rayon.
   * Penanganan otomatis kondisi ketika seluruh Penilik Jalan di wilayah terkait sedang penuh (`Menunggu Penugasan`).
5. **UC-H — Melihat Dashboard Prioritas Infrastruktur (2 Skenario BDD):**
   * Kartu metrik KPI dinamis yang dihitung dari tiket yang sama dengan tabel (ikut filter), ringkasan zona risiko wilayah, dan peta sebaran kerusakan jalan dengan gradasi warna tingkat keparahan (*severity*).
   * Filter multi-parameter berdasarkan Wilayah, Status, dan Kategori dengan penanganan kondisi hasil filter kosong.

---

## 🧭 Cakupan Fitur Sprint 2 (14 Skenario BDD)

Alur status tiket: `Dilaporkan → Disetujui / Menunggu Inspeksi → (Menunggu Penugasan →) Ditugaskan → Terinspeksi → Dalam Proses → Selesai`. Tiket `Disetujui` wajib ditugaskan Admin lebih dulu (`Ditugaskan`, atau `Menunggu Penugasan` bila tidak ada penilik tersedia); Penilik Jalan hanya menginspeksi tiket yang ditugaskan kepadanya (`Ditugaskan`, atau `Menunggu Inspeksi` dengan dirinya sebagai penilik). Setiap perubahan status dicatat di tabel `riwayat_status` (linimasa) dan otomatis membuat **satu notifikasi per warga pelapor** tiket tersebut (`app/services/alur_status.py`). Satu warga memberi satu rating per tiket, meski dua laporannya digabung ke tiket yang sama.

1. **UC-C — Lacak Status Laporan (`/lacak`, 2 skenario):** warga mencari laporannya dengan ID Laporan (`LAP-2026-0001`), melihat skor severity AI, prioritas, linimasa vertikal, riwayat status, serta foto laporan/survei/selesai. Laporan milik warga lain dianggap tidak ditemukan.
2. **UC-D — Data Master (`/master-data`, 2 skenario):** Admin menambah wilayah rayon dan Penilik Jalan (NIP 18 digit, unik) serta mengubah ketersediaan petugas. Penilik baru mendapat kata sandi sementara yang ditampilkan sekali, dan bisa login dengan NIP.
3. **UC-E — Inspeksi Lapangan (`/TugasLapangan`, 2 skenario):** Penilik Jalan hanya melihat tiket di wilayahnya, mengisi dimensi kerusakan, catatan teknis, rekomendasi penanganan, dan foto survei → status `Terinspeksi`.
4. **UC-F — Update Perbaikan (3 skenario):** Admin menerbitkan SPK (nomor unik + tim pelaksana) dari halaman Work Order → `Dalam Proses`; Penilik/Admin memperbarui progres dan menutup tiket → `Selesai` (wajib foto bukti).
5. **UC-I — Notifikasi (`/notifikasi`, 1 skenario):** daftar notifikasi dengan lencana jumlah belum dibaca; klik notifikasi menandainya terbaca dan membuka progres laporan.
6. **UC-J — Rating & Ulasan (2 skenario):** setelah `Selesai`, warga memberi 1–5 bintang dan ulasan (sekali per laporan).
7. **UC-L — Laporan Kinerja Infrastruktur (`/laporan-kinerja`, 2 skenario):** Kepala Bidang/Admin memfilter periode & wilayah, melihat KPI, tingkat dan rata-rata waktu penyelesaian, **rata-rata durasi per tahap** (Verifikasi, Penugasan, Inspeksi Lapangan, Penerbitan SPK, Perbaikan — dalam hari, keseluruhan dan per prioritas, dari `riwayat_status`), **tiket aktif menurut umur** beserta tahap saat ini, statistik risiko per wilayah dan per prioritas, serta rating warga. Rekap dapat diunduh sebagai CSV (rekap wilayah / detail tiket) atau dicetak/disimpan sebagai PDF lewat browser. Ukuran berbasis SLA (kepatuhan SLA, status Tepat Waktu/Terlambat) dihapus atas masukan asisten dosen.

---

## ✅ Cakupan Fitur Sprint 3 (31 Skenario BDD)

Seluruh backlog Sprint 3 dan carry-over Sprint 2 sudah **terimplementasi dan lulus pengujian**: 31 skenario di 8 file bertag `@sprint3` (29 skenario fitur + 2 skenario integrasi), dijalankan sebagai 32 kasus uji karena Scenario Outline rekomendasi tutup punya 2 contoh. Bersama Sprint 1 (17) dan Sprint 2 (14), totalnya **63 kasus uji BDD + 4 E2E Selenium, semuanya Passed**.

Alur status tiket Sprint 3 menambah status akhir `Ditutup`: `Dilaporkan → Disetujui / Menunggu Inspeksi / Ditutup`, `Disetujui → Ditugaskan / Menunggu Penugasan`, `Terinspeksi → Dalam Proses / Ditutup`, `Dalam Proses → Selesai`. Rincian aturan bisnis ada di [PRD bagian 5](prd.md#5-sprint-3--implementasi): BR-1 foto tanpa deteksi, BR-2 hitung ulang setelah inspeksi, BR-4 status `Ditutup`, BR-5 tolak & tinjauan manual. BR-8 (pengiriman notifikasi) sempat dibuat lalu dihapus atas keputusan tim. PRD juga memuat diagram alur status dan RBAC aksi baru.

| Backlog | PJ | Feature `@sprint3` (`tests/features/`) | Status |
| :--- | :--- | :--- | :---: |
| Memperbarui Status Perbaikan & Notifikasi Otomatis (status `Ditutup`) | Rizaldi | `uc_b_tutup_tiket` | ✅ Selesai |
| Menerima Notifikasi Perubahan Status (badge & toast tanpa refresh, Notification API browser) | Alfarrel | `uc_i_push_notifikasi` | ✅ Selesai |
| Memantau Laporan Ringkasan Kinerja (grafik Chart.js) | Alfarrel | `uc_l_grafik_kinerja` | ✅ Selesai |
| Carry-over Sprint 2: hitung ulang risk score, temuan baru, kunjungan lanjutan, foto tanpa deteksi AI | Alfarrel / Alfarrel / Rizaldi / keduanya | `uc_e_hitung_ulang_risiko`, `uc_e_temuan_baru`, `uc_f_kunjungan_lanjutan`, `uc_a_tinjauan_manual` | ✅ Selesai |
| Integrasi & Pengujian BDD Seluruh Fitur | keduanya | semua feature di atas | ✅ Selesai |

Rincian implementasi per bagian:
* Bagian 1A — hitung ulang Risk Score setelah inspeksi (`uc_e_hitung_ulang_risiko` + 21 uji cepat di `tests/test_sprint3_risiko.py`); form inspeksi mewajibkan konfirmasi kategori dan tingkat kerusakan lapangan.
* Bagian 1B — status akhir **`Ditutup`** dengan alasan wajib (tombol **Tolak** di Verifikasi; **Rekomendasikan Tutup** oleh penilik lalu **Konfirmasi Tutup Tiket** / **Tolak Rekomendasi** oleh Admin, SPK ditahan selama tertunda) dan **tinjauan manual** (AI tidak pernah menolak foto valid): `uc_b_tutup_tiket`, `uc_a_tinjauan_manual`, Scenario Outline rekomendasi tutup, skenario UC-A yang direvisi, + 53 uji cepat di `tests/test_sprint3_tutup.py`. Label tinjauan manual hanya hilang bila laporan terdeteksi AI digabung selama tiket masih `Dilaporkan` (keputusan tim 5.9 no. 10).
* Bagian 2A — **temuan baru** oleh Penilik Jalan (`uc_e_temuan_baru`, + 31 uji cepat di `tests/test_sprint3_temuan.py`): form "Catat Temuan Baru" di Tugas Lapangan (foto, kategori, deskripsi, titik peta) memakai alur laporan warga yang sama (BR-1/BR-2/BR-3); tiket baru bersumber "Temuan Penilik" tanpa warga pelapor dan tanpa notifikasi warga. `laporan.id_warga` kini boleh kosong (migrasi otomatis: PostgreSQL `DROP NOT NULL`, SQLite bangun ulang tabel tanpa kehilangan data).
* Bagian 2B — **perbaikan sementara & kunjungan lanjutan** (`uc_f_kunjungan_lanjutan`, + 32 uji cepat di `tests/test_sprint3_kunjungan.py`): centang "Perbaikan sementara" + tanggal kunjungan lanjutan (setelah hari ini) di form progres penilik dan Admin; hanya satu jadwal aktif (jadwal ulang tercatat di riwayat); "Catat Kunjungan Lanjutan" boleh sebelum tanggalnya; selama jadwal aktif belum dicatat, "Selesai" ditolak di UI dan backend. Jadwal adalah rencana kerja, bukan tenggat. Tiket `Ditutup` tidak dihitung sebagai aktif maupun Selesai (Dashboard, Work Order, Tugas Lapangan, deduplikasi, rating) dan ditampilkan terpisah per alasan di Laporan Kinerja.
* Bagian 3 — **status pengiriman & Kirim ulang notifikasi (BR-8)**: halaman Notifikasi Gagal, tombol Kirim Ulang, kanal luar tersimulasi, dan `SCMS_NOTIF_TINGKAT_GAGAL` tidak ada lagi. Notifikasi in-app di `/notifikasi` tetap. Kolom `notifikasi.status_kirim`/`jumlah_percobaan`/`waktu_percobaan_terakhir` dibiarkan sebagai kolom usang. Penjaga regresi: 12 uji cepat di `tests/test_tanpa_notifikasi_gagal.py`.
* Bagian 4 — **grafik Laporan Kinerja** (`uc_l_grafik_kinerja`, step di `tests/step_definitions/test_uc_l.py`, + 7 uji cepat di `tests/test_laporan_kinerja.py`): empat grafik Chart.js 4.4.1 di `/laporan-kinerja` (tren tiket masuk vs selesai per minggu Senin–Minggu WIB, distribusi prioritas, rata-rata durasi per tahap, rekap selesai/aktif per wilayah). Angka grafik dibuat oleh `data_grafik()` dari struktur yang sama dengan tabel dan ditaruh di `#dataGrafikKinerja` (JSON) sehingga bisa diuji tanpa canvas. Mengikuti filter periode/wilayah; tiket `Ditutup` tidak masuk grafik; periode kosong tanpa grafik. Bila Chart.js gagal dimuat, muncul pesan dan tabel tetap lengkap.
* Bagian 5 — **notifikasi tanpa refresh** (`uc_i_push_notifikasi`, step di `tests/step_definitions/test_uc_i_push_notifikasi.py`, + 30 uji cepat di `tests/test_sprint3_notifikasi_langsung.py`): halaman warga (Beranda, Buat Laporan, Lacak, Notifikasi) memanggil `GET /api/notifikasi/belum-dibaca` setiap `SCMS_POLL_NOTIF_DETIK` detik (bawaan 15; tes memakai 1). Badge `#badgeNotif` diperbarui tanpa memuat ulang, notifikasi yang belum tampil memunculkan toast `#toastNotif`, dan bila warga mengizinkan, notifikasi browser (Notification API) berjudul "Status laporan <ID> diperbarui". Izin ditolak atau browser tanpa API: toast saja, tanpa galat. Endpoint hanya untuk Warga (tanpa login 401 tanpa data, staf 403). Tombol "Aktifkan notifikasi browser" ada di halaman Notifikasi. Tanpa Web Push/VAPID/service worker.
* Bagian 6 — **integrasi seluruh fitur** (`integrasi_alur_penuh`, step di `tests/step_definitions/test_integrasi_alur_penuh.py`): satu tiket dibawa melewati semua aktor dan status lewat rute web sungguhan (login per aktor, form POST, halaman dan endpoint JSON), tanpa menyiapkan status di database. Jalur perbaikan: laporan warga → Disetujui → Ditugaskan → inspeksi (Risk Score dihitung ulang) → SPK → Selesai → rating, dengan pemeriksaan linimasa, satu notifikasi per perubahan status yang tampil di halaman Notifikasi warga, dan Laporan Kinerja (grafik + tabel). Jalur tolak: laporan → Tolak (`Ditutup`) dengan alasan di notifikasi, rating ditolak, dan tiket tampil terpisah di Laporan Kinerja tanpa grafik. `generate_bdd_report.py` kini mengelompokkan fitur bertag `@sprint3` sebagai Sprint 3.

---

## 📂 Struktur Direktori Proyek

```text
scms-ai-pupr/
├── app/
│   ├── controllers/                 # Logika bisnis & orkestrasi per Use Case
│   │   ├── kontrol_autentikasi.py   # Controller UC-K (Login Multi-Aktor)
│   │   ├── kontrol_pelaporan.py     # Controller UC-A (Wizard 4-Step & AI CV/NLP)
│   │   ├── kontrol_verifikasi.py    # Controller UC-B (Verifikasi & Skor Ambigu)
│   │   ├── kontrol_penugasan.py     # Controller UC-G (Penugasan Penilik & Prioritas)
│   │   ├── kontrol_dashboard.py     # Controller UC-H (Dashboard Prioritas & GIS)
│   │   ├── kontrol_lacak.py         # Controller UC-C & UC-J (Lacak Laporan, Rating)
│   │   ├── kontrol_master_data.py   # Controller UC-D (Wilayah & Penilik Jalan)
│   │   ├── kontrol_inspeksi.py      # Controller UC-E (Inspeksi Lapangan)
│   │   ├── kontrol_penanganan.py    # Controller UC-F (SPK & Progres Perbaikan)
│   │   ├── kontrol_notifikasi.py    # Controller UC-I (Notifikasi Warga)
│   │   └── kontrol_laporan_kinerja.py # Controller UC-L (Rekap Kinerja, Durasi per Tahap, Umur Tiket & Ekspor CSV)
│   ├── models/
│   │   └── entities.py              # Definisi 10 Tabel Physical Data Model (SQLAlchemy)
│   ├── services/
│   │   ├── ai_service.py            # Validasi foto, Computer Vision & NLP (simulasi / YOLOv8 / ST)
│   │   ├── deduplikasi.py           # Aturan deduplikasi spasial-semantik (BR-3)
│   │   ├── risk_scoring.py          # Formula Risk Score & tingkat prioritas (BR-2)
│   │   ├── alur_status.py           # Perubahan status + riwayat + notifikasi otomatis
│   │   └── penyimpanan.py           # Simpan foto unggahan & pembuat ID berurutan
│   ├── auth.py                      # Sesi login & pembatasan akses per peran
│   ├── static/
│   │   └── images/                  # Aset visual dan logo instansi
│   ├── views/templates/             # Antarmuka pengguna (Jinja2, Tailwind CSS lokal, Leaflet.js)
│   │   ├── login.html
│   │   ├── buat_laporan.html
│   │   ├── verifikasi_detail.html
│   │   ├── work_order_list.html
│   │   └── dashboard_prioritas.html
│   ├── database.py                  # Konfigurasi engine & session SQLite/SQLAlchemy
│   └── main.py                      # Entrypoint aplikasi & routing FastAPI terintegrasi
├── database/
│   ├── seed.py                      # Seeder data awal sesuai skenario BDD & Mockup
│   └── foto_demo.py                 # Pembuat foto demo berlabel untuk tiket seed (app/static/demo/)
├── docs/
│   ├── activity_diagrams/           # File PlantUML (.puml) Activity Diagram 12 Use Case
│   └── sequence_diagrams/           # File PlantUML (.puml) Sequence Diagram 12 Use Case
├── tests/
│   ├── features/                    # Spesifikasi skenario Gherkin (.feature)
│   ├── step_definitions/            # Pytest-BDD: 17 Sprint 1 + 14 Sprint 2 + 32 Sprint 3 + 4 E2E Selenium
│   ├── test_keamanan_dan_logika.py  # Uji cepat Sprint 1: hak akses, unggah foto, deduplikasi, risk score
│   ├── test_sprint2.py              # Uji cepat Sprint 2: hak akses, kepemilikan data, alur status, notifikasi
│   ├── test_laporan_kinerja.py      # Uji cepat UC-L: hak akses, durasi per tahap, umur tiket aktif, filter, ekspor CSV
│   ├── test_audit_sprint2.py        # Uji regresi temuan audit pra-Sprint 3 (A-01…A-10, B-01…B-05, C-05, C-06, D-01…D-05, E-01, E-04)
│   ├── test_tanpa_sla.py            # Uji regresi penghapusan SLA (revisi asisten dosen)
│   ├── test_tampilan_tiket.py       # Uji tampilan detail tiket: posisi lencana prioritas, warna, foto & kotak deteksi
│   ├── test_sprint3_risiko.py       # Uji cepat Sprint 3 (CO-1): tingkat kerusakan 3/5/7/9, hitung ulang Risk Score, penggabungan setelah inspeksi
│   ├── test_sprint3_tutup.py        # Uji cepat Sprint 3 (BR-4/BR-5, CO-4): status Ditutup, rekomendasi tutup, tinjauan manual
│   ├── test_sprint3_temuan.py       # Uji cepat Sprint 3 (CO-2): temuan penilik, id_warga kosong, migrasi skema
│   ├── test_sprint3_kunjungan.py    # Uji cepat Sprint 3 (CO-3): perbaikan sementara & kunjungan lanjutan
│   └── test_tanpa_notifikasi_gagal.py # Uji regresi penghapusan Notifikasi Gagal & Kirim Ulang (BR-8)
├── reports/                         # Laporan pengujian (lihat "Membuat Laporan Pengujian")
│   ├── cucumber.json                # Hasil BDD format Cucumber (pytest-bdd --cucumberjson)
│   ├── cucumber_bdd_report.html     # Laporan BDD per sprint (dibuat generate_bdd_report.py)
│   ├── selenium_e2e_report.html     # pytest-html: 63 skenario BDD + 4 E2E Selenium
│   └── dokumentasi_testing_scms.html # pytest-html: seluruh 708 tes
├── generate_bdd_report.py           # Pembuat cucumber_bdd_report.html dari cucumber.json
├── pytest.ini                       # Konfigurasi pytest runner
├── requirements.txt                 # Daftar dependensi paket Python
├── requirements-ai.txt              # (Opsional) model AI sungguhan: ultralytics, sentence-transformers
└── README.md                        # Dokumentasi utama proyek
```

---

## ⚙️ Cara Menjalankan Proyek (Panduan Instalasi dari Awal)

Ada dua cara memasang aplikasi:

* **Opsi A — Lokal dengan Python (`venv`)**: cocok untuk pengembangan dan menjalankan pengujian.
* **Opsi B — Docker Compose**: aplikasi + PostgreSQL langsung jalan dalam container.

### Prasyarat

| Perangkat lunak | Wajib? | Keterangan |
| :--- | :--- | :--- |
| **Git** | Wajib | Untuk mengunduh (clone) repositori |
| **Python 3.10+** | Wajib (Opsi A) | Diuji dengan Python 3.13 (image Docker memakai 3.12). Di Windows centang *Add python.exe to PATH* saat instalasi |
| **PostgreSQL 14+** | Opsional | Bila tidak dipasang, aplikasi memakai **SQLite** (berkas `scms_dev.db`, tanpa instalasi apa pun) |
| **Google Chrome / Microsoft Edge** | Untuk pengujian BDD & E2E | Selenium Manager mengunduh driver browser secara otomatis |
| **Docker Desktop / Docker Engine** | Wajib (Opsi B) | Termasuk plugin `docker compose` |
| **Node.js 18+** | Opsional | Hanya untuk mem-build ulang Tailwind CSS (lihat catatan di langkah 4) |

> Pada contoh perintah di bawah, pengguna macOS/Linux bisa mengganti `python` dengan `python3` bila `python` tidak dikenali.

---

### Opsi A — Instalasi Lokal (Python `venv`)

#### 1. Clone repositori lalu masuk ke foldernya
```bash
git clone https://github.com/AgilePemdigi-2026/SCMS-AI-PPL-PRAK.git
cd SCMS-AI-PPL-PRAK
```

#### 2. Buat Virtual Environment (`venv`)
```bash
python -m venv venv
```

#### 3. Aktifkan Virtual Environment
* **Windows (PowerShell / CMD):**
  ```powershell
  venv\Scripts\activate
  ```
  Bila PowerShell menolak dengan pesan *running scripts is disabled*, jalankan sekali `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, lalu ulangi perintah di atas.
* **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```
Awalan `(venv)` muncul di prompt terminal bila berhasil. Aktifkan ulang venv setiap kali membuka terminal baru.

#### 4. Instal seluruh dependensi
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

> **Tailwind CSS tanpa CDN.** Halaman memakai `app/static/css/tailwind.css` yang sudah di-build dan ikut di-commit, jadi aplikasi (dan image Docker) tidak butuh Node.js maupun internet untuk tampil rapi. Node.js hanya dibutuhkan bila mengubah kelas Tailwind di template atau `app/static/js/`: jalankan `npm install` sekali, lalu `npm run build:css` (atau `npm run watch:css` saat mengembangkan), dan commit `tailwind.css` yang baru. `tests/test_css_lokal.py` gagal bila ada template yang kembali memakai CDN atau CSS belum di-build ulang untuk kelas yang dicek.

#### 5. Buat berkas `.env` dan pilih database
Salin contoh konfigurasi:
```bash
cp .env.example .env        # macOS / Linux
copy .env.example .env      # Windows (PowerShell / CMD)
```
Buka `.env` dengan editor teks, lalu pilih **salah satu** database:

* **5a. SQLite (paling mudah, tanpa instalasi tambahan).** Beri tanda `#` di depan baris `DATABASE_URL`:
  ```
  python -c "import re,secrets,pathlib; p=pathlib.Path('.env'); s=p.read_text(); s=re.sub(r'(?m)^DATABASE_URL=', '# DATABASE_URL=', s); s=re.sub(r'(?m)^SCMS_SECRET_KEY=.*', 'SCMS_SECRET_KEY='+secrets.token_hex(32), s); p.write_text(s); print('OK: .env memakai SQLite dan secret key baru')"
  ```
  Tanpa `DATABASE_URL`, aplikasi memakai berkas `scms_dev.db` yang dibuat otomatis.
  > ⚠️ Bila baris ini dibiarkan apa adanya tanpa PostgreSQL yang berjalan, seeder dan server gagal dengan pesan `connection to server at "localhost" ... port 5432 failed: Connection refused`.

* **5b. PostgreSQL.** Pastikan layanan PostgreSQL berjalan, lalu buat database kosong (ganti `postgres` dengan nama user PostgreSQL Anda):
  ```bash
  psql -U postgres -c "CREATE DATABASE scms_pupr_db;"
  ```
  (Bisa juga lewat pgAdmin: *Databases → Create → Database…* dengan nama `scms_pupr_db`.) Lalu sesuaikan user, password, host, dan port di `.env`:
  ```
  DATABASE_URL=postgresql+psycopg2://postgres:PASSWORD_POSTGRES_ANDA@localhost:5432/scms_pupr_db
  ```

Isi juga `SCMS_SECRET_KEY` (penanda tangan cookie sesi login) dengan string acak. Buat nilainya dengan:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

`SCMS_PRODUKSI` (bawaan `0`): isi `1` di server produksi untuk **menyembunyikan alat bantu demo/pengujian** — blok "Kredensial Aktor untuk Pengujian" di `/Login`, tombol berkas uji coba (Sampel Valid, Uji Ukuran >10MB, Uji Non-Jalan) dan tombol "Isi Contoh Deskripsi" di `/lapor`, serta tombol "Simulasi Skenario Filter Kosong" di `/Dashboard`. Nilai dibaca setiap request (`app/konfigurasi.py::mode_produksi()`). `docker-compose.coolify.yml` memakai `1` secara bawaan; `docker-compose.yml` lokal dan `.env.docker.example` memakai `0`. Label "(simulasi)" / "Mode simulasi AI" tidak terpengaruh (mengikuti `SCMS_CV_BACKEND`).

#### 6. Isi data awal (Database Seeder)
> Database lama dari Sprint 1 tetap bisa dipakai: saat aplikasi dijalankan, kolom baru (koordinat laporan, alamat domisili) ditambahkan otomatis. Jalankan seeder hanya untuk mengisi ulang data contoh.
> ⚠️ Seeder **menghapus seluruh tabel** lalu mengisinya ulang. Untuk database selain SQLite (mis. PostgreSQL) seeder menolak berjalan kecuali diberi `--force`.
```bash
python -m database.seed            # SQLite (opsi 5a)
python -m database.seed --force    # PostgreSQL (opsi 5b): hanya jika memang ingin mereset
```
Bila berhasil, muncul pesan `✅ Database berhasil dibuat dan diisi dengan Data Mockup & Skenario BDD!`.

> **Foto demo.** Laporan seed memakai foto di `app/static/demo/` (ikut di-commit dan masuk image Docker; `app/static/uploads/` hanya untuk unggahan warga dan disimpan di volume). Foto ini ilustrasi buatan `database/foto_demo.py` berlabel **"FOTO DEMO"**, bukan foto lapangan. Untuk membuat ulang: `python -m database.foto_demo`; untuk memakai foto lapangan sungguhan, simpan JPEG dengan nama yang sama di folder itu.

#### 7. Jalankan server aplikasi web
```bash
uvicorn app.main:app --reload
```
Bila port 8000 sudah dipakai program lain, tambahkan `--port 8001` dan ganti port pada alamat di bawah. Setelah server aktif, buka browser dan akses tautan berikut:
* **Halaman Login Utama (`UC-K`):** `http://127.0.0.1:8000/Login`
* **Form Pelaporan Warga 4 Langkah (`UC-A`, login Warga):** `http://127.0.0.1:8000/lapor`
* **Dashboard Prioritas & Peta GIS (`UC-H`, login staf):** `http://127.0.0.1:8000/Dashboard`
* **Verifikasi Laporan & Evaluasi AI (`UC-B`, login Admin/Kabid):** `http://127.0.0.1:8000/verifikasi`
* **Penugasan Penilik Jalan & SPK (`UC-G`, login Admin/Kepala Bidang):** `http://127.0.0.1:8000/work-orders` (Penilik Jalan dialihkan ke Tugas Lapangan)

**Cek instalasi berhasil:** login di `/Login` dengan `admin@dpupr.surabaya.go.id` dan kata sandi `password123` (lihat [Akun Kredensial Pengujian](#-akun-kredensial-pengujian-demo-login)). Halaman beralih ke Dashboard Prioritas & Peta GIS dan antrean prioritas menampilkan tiket `REP-2026-…` dari data seed. Peta memuat ubin OpenStreetMap dan Leaflet dari internet, jadi butuh koneksi internet.

#### 8. Jalankan pengujian otomatis
Pengujian **selalu** memakai database terpisah `scms_test.db`, sehingga database di `.env` tidak tersentuh.
```bash
pytest -v                                          # semua 708 tes: 63 BDD + 4 E2E Selenium + 641 uji cepat (butuh Chrome/Edge)
pytest tests --ignore=tests/step_definitions -v    # 641 uji cepat saja, tanpa browser
HEADLESS=1 pytest -v                               # browser tanpa jendela
```

#### Membuat laporan pengujian
Keempat berkas di `reports/` dibuat ulang dengan tiga perintah berikut (butuh `pytest-html`, sudah ada di `requirements.txt`). Jalankan dari folder proyek dengan venv aktif. Perintah 1 harus dijalankan sebelum perintah 3, karena perintah 3 membaca `reports/cucumber.json`.
```bash
# 1. BDD (63 skenario) + 4 E2E Selenium -> reports/cucumber.json + reports/selenium_e2e_report.html
HEADLESS=1 python -m pytest tests/step_definitions --cucumberjson=reports/cucumber.json --html=reports/selenium_e2e_report.html --self-contained-html

# 2. Seluruh 708 tes -> reports/dokumentasi_testing_scms.html
HEADLESS=1 python -m pytest --html=reports/dokumentasi_testing_scms.html --self-contained-html

# 3. reports/cucumber.json -> reports/cucumber_bdd_report.html (dikelompokkan Sprint 1 / Sprint 2 / Sprint 3)
python generate_bdd_report.py
```
Di PowerShell, ganti awalan `HEADLESS=1 ` dengan `$env:HEADLESS = "1";` sebelum perintah. Hapus `HEADLESS=1` bila ingin melihat jendela browser. Pengelompokan sprint diatur di `SPRINT_UC` pada `generate_bdd_report.py` (Sprint 1: UC-K, A, B, G, H; Sprint 2: UC-C, D, E, F, I, J, L; Sprint 3: semua feature bertag `@sprint3`).

---

### Opsi B — Docker Compose (aplikasi + PostgreSQL)

```bash
git clone https://github.com/AgilePemdigi-2026/SCMS-AI-PPL-PRAK.git
cd SCMS-AI-PPL-PRAK
cp .env.docker.example .env.docker      # Windows: copy .env.docker.example .env.docker
```
Buka `.env.docker`, lalu isi minimal `POSTGRES_PASSWORD` dan `SCMS_SECRET_KEY` (buat dengan perintah `secrets.token_hex(32)` di langkah 5 Opsi A). Kemudian:
```bash
docker compose --env-file .env.docker up -d --build
docker compose --env-file .env.docker run --rm app python -m database.seed --force   # sekali saja: isi data demo
```
Aplikasi terbuka di `http://localhost:8000/Login` (port diatur lewat `APP_PORT`). Perintah lain:
```bash
docker compose --env-file .env.docker logs -f app    # lihat log aplikasi
docker compose --env-file .env.docker down           # hentikan (data tetap tersimpan di volume)
```
Untuk server produksi (Coolify) dipakai `docker-compose.coolify.yml` dengan `SCMS_PRODUKSI=1`.

---

### Mengatasi masalah instalasi

| Gejala | Penyebab | Solusi |
| :--- | :--- | :--- |
| `connection to server at "localhost" ... port 5432 failed: Connection refused` | `.env` mengarah ke PostgreSQL yang belum berjalan/terpasang | Jalankan layanan PostgreSQL, atau pakai SQLite (langkah 5a) |
| `database "scms_pupr_db" does not exist` | Database PostgreSQL belum dibuat | Jalankan `CREATE DATABASE scms_pupr_db;` (langkah 5b) |
| `password authentication failed for user ...` | User/password di `DATABASE_URL` salah | Samakan dengan akun PostgreSQL Anda |
| `RuntimeError: Refusing to drop all tables on postgresql...` | Pengaman seeder untuk database non-SQLite | Jalankan `python -m database.seed --force` |
| `ModuleNotFoundError: No module named 'fastapi'` (atau modul lain) | venv belum aktif / dependensi belum terpasang | Aktifkan venv (langkah 3), lalu `pip install -r requirements.txt` |
| `running scripts is disabled on this system` (PowerShell) | Kebijakan eksekusi PowerShell | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `[Errno 98] Address already in use` / `[WinError 10048]` | Port 8000 dipakai program lain | `uvicorn app.main:app --reload --port 8001` |
| Tes BDD/E2E gagal membuka browser | Chrome/Edge belum terpasang atau versinya tidak cocok dengan driver | Pasang/perbarui Chrome atau Edge, lalu ulangi; atau jalankan uji cepat saja |
---

## 🤖 Mode AI

Semua fitur AI melewati satu layanan (`app/services/ai_service.py`) dan backend-nya dipilih lewat `.env`:

| Variabel | Bawaan | Pilihan lain |
| :--- | :--- | :--- |
| `SCMS_CV_BACKEND` | `simulasi` — **tidak ada model**; kategori & severity ditentukan dari **nama berkas** (nama berisi `kucing`, `selfie`, `mobil`, dst. atau `tanpa_deteksi` → "Perlu tinjauan manual", tidak ditolak; `retak` → Retak Permukaan; `amblas` → Jalan Amblas) | `yolov8` + `SCMS_YOLO_WEIGHTS=<path .pt>` (model kerusakan jalan, mis. dilatih pada RDD2022: D00/D10/D20 → Retak, D40 → Berlubang) |
| `SCMS_NLP_BACKEND` | `leksikal` — kemiripan kata (tanpa model) | `sentence-transformers` (model `SCMS_ST_MODEL`, bawaan `paraphrase-multilingual-MiniLM-L12-v2`) |

* Foto **benar-benar diunggah** dan diperiksa isinya (harus JPEG/PNG asli, ≤ 10 MB), lalu disimpan di `app/static/uploads/`.
* Dalam mode simulasi, UI menampilkan label **"Mode simulasi AI"** dan tidak menampilkan angka confidence.
* Model sungguhan: `pip install -r requirements-ai.txt`. Jika library/bobot model tidak ditemukan, aplikasi mencatat peringatan dan kembali ke mode simulasi.

### Memakai model YOLOv8 v4

1. Salin dua file hasil `export_v4` (Google Drive `scms_ai_runs/export_v4/`) ke `models/scms_v4/`:
   `yolov8_infra_best.pt` dan `model_config.json`. Folder `models/` tidak ikut di-commit (lihat `.gitignore`).
2. Isi `.env`:
   ```
   SCMS_CV_BACKEND=yolov8
   SCMS_YOLO_WEIGHTS=models/scms_v4/yolov8_infra_best.pt
   ```
3. `pip install -r requirements-ai.txt`, lalu jalankan ulang aplikasi. Header halaman lapor menampilkan `mode: yolov8`.

Setelan inferensi dibaca otomatis dari `model_config.json` (dipilih dari data validasi saat training):
ukuran gambar 800, ambang confidence **Jalan Berlubang 0,26** dan **Retak Permukaan 0,20**, NMS IoU 0,6, *agnostic NMS* mati.
Model v4 hanya mengenali dua kelas (Jalan Berlubang, Retak Permukaan); Jalan Amblas tetap dipilih oleh warga/petugas.

## 🛡️ Hak Akses per Peran

| Halaman / Aksi | Warga | Admin (PPK) | Kepala Bidang | Penilik Jalan |
| :--- | :---: | :---: | :---: | :---: |
| `/Beranda`, `/lapor`, `/lacak`, `/notifikasi` | ✅ | – | – | – |
| `/Dashboard` | – | ✅ | ✅ | 👁️ wilayahnya sendiri |
| `/verifikasi` | – | ✅ | 👁️ lihat saja | – |
| `/work-orders` | – | ✅ | 👁️ lihat saja | ↪️ dialihkan ke `/TugasLapangan` (tiket miliknya: `/TugasLapangan/{id}`) |
| `/master-data` | – | ✅ | 👁️ lihat saja | – |
| `/laporan-kinerja`, `/laporan-kinerja/unduh` (CSV) | – | ✅ | ✅ | – |
| `/TugasLapangan` (inspeksi & progres) | – | – | – | ✅ (hanya tiket yang ditugaskan kepadanya) |
| Setujui / tugaskan / terbitkan SPK / ubah data master | – | ✅ | – | – |
| Tolak tiket (→ `Ditutup`), konfirmasi / tolak rekomendasi tutup | – | ✅ | 👁️ lihat saja | Rekomendasikan Tutup (tiket yang ditugaskan kepadanya) |
| Catat temuan baru (`/TugasLapangan/{id}/temuan`) | – | – | – | ✅ dari tiket aktif yang ditugaskan kepadanya |
| Perbaikan sementara & catat kunjungan lanjutan (`.../progres`, `.../kunjungan`) | – | ✅ (panel Work Order) | 👁️ lihat jadwal | ✅ tiket yang ditugaskan kepadanya |

Halaman tanpa login dialihkan ke `/Login`; peran yang tidak berhak mendapat `403`. Sesi berakhir otomatis jika akun dinonaktifkan. *Exposure* tiket dihitung dari jumlah **warga berbeda** yang melapor, sehingga satu warga yang mengirim ulang laporan tidak menaikkan prioritas.

---

## 🔒 Keamanan

Perlindungan yang aktif (diuji di `tests/test_hardening_keamanan.py`):

| Kode | Perlindungan | Rincian |
| :--- | :--- | :--- |
| C-01 | **Sesi berakhir saat logout** | Cookie `scms_session` hanya berisi `id`, `peran`, dan `versi` (tanpa nama/email). Setiap request membaca akun dari database dan menolak sesi bila akun nonaktif, peran berubah, atau `versi` cookie ≠ kolom `versi_sesi` akun. Logout dan ganti password menaikkan `versi_sesi`, sehingga salinan cookie lama (di perangkat mana pun) langsung tidak berlaku. Kolom `versi_sesi` ditambahkan lewat migrasi ringan di `app/database.py` (tanpa reseed). |
| C-02 | **Dokumentasi API tertutup di produksi** | Bila `SCMS_PRODUKSI=1`, `/docs`, `/redoc`, dan `/openapi.json` menghasilkan 404 (dibaca saat aplikasi dibuat). Di lokal tetap tersedia. |
| C-03 | **Batas percobaan login** | Maks. `SCMS_LOGIN_MAKS_GAGAL` (bawaan 5) gagal per identifier dalam `SCMS_LOGIN_JEDA_MENIT` (bawaan 15) menit, dan `SCMS_LOGIN_MAKS_GAGAL_IP` (bawaan 20) per IP. Saat terkunci halaman login menampilkan "Terlalu banyak percobaan. Coba lagi dalam N menit." dengan status 429. Login sukses mereset hitungan identifier. IP diambil dari `CF-Connecting-IP`, lalu `X-Forwarded-For` pertama, lalu alamat soket. Penghitung disimpan di memori proses (hilang saat restart). |
| C-04 | **Perlindungan CSRF & logout lewat POST** | Untuk POST/PUT/PATCH/DELETE, header `Origin` (atau `Referer` bila `Origin` tidak ada) harus ber-host sama dengan request (menghormati `X-Forwarded-Host`/`X-Forwarded-Proto`); bila beda → 403. Tanpa keduanya (klien non-browser) diizinkan. Logout hanya lewat `POST /Logout`; `GET /Logout` menampilkan halaman konfirmasi dengan tombol "Keluar". |
| – | **Header keamanan** | Semua respons: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`. |

### Mengganti password di server

`password123` **hanya untuk lokal/demo** (seed data dan pengujian otomatis memakainya). Setelah deploy, ganti password akun staf (dan akun demo yang tidak dipakai) di server lewat terminal container aplikasi di Coolify (*Application → Terminal*):

```bash
python -m database.ganti_password --semua-staf                       # tiap Admin/Kabid/Penilik ditanya bergiliran; Enter kosong = lewati
python -m database.ganti_password --identifier admin@dpupr.surabaya.go.id   # satu akun (email / no. HP / NIK / NIP)
```

Password diketik tersembunyi (getpass) dua kali, **tidak pernah** sebagai argumen. Minimal 10 karakter dan `password123` ditolak. Password di-hash dengan bcrypt dan `versi_sesi` akun dinaikkan, sehingga semua sesi lama akun itu berakhir. Skrip tidak pernah dijalankan otomatis.

---

## 🔐 Akun Kredensial Pengujian (Demo Login)

Seluruh akun pengujian di bawah ini menggunakan kata sandi: **`password123`**

> Daftar akun ini juga tampil di halaman `/Login` selama `SCMS_PRODUKSI=0`; di server produksi (`SCMS_PRODUKSI=1`) blok tersebut tidak dirender.

| Peran Aktor | Identifier (No. HP / Email) | Halaman Tujuan Setelah Login |
| :--- | :--- | :--- |
| **Warga** | `0812xxxxxxx` (atau NIK `3578010101900001`) | `/Beranda` (Form Pelaporan Warga) |
| **Warga kedua** | `0813xxxxxxx` (pelapor tiket REP-2026-00298) | `/Beranda` |
| **Admin (PPK)** | `admin@dpupr.surabaya.go.id` | `/Dashboard` (Dashboard Prioritas & Verifikasi) |
| **Penilik Jalan** | `budi.santoso@dpupr.surabaya.go.id` (atau NIP `198501012015021001`) | `/TugasLapangan` (Inspeksi & Update Perbaikan) |
| **Kepala Bidang** | `kabid@dpupr.surabaya.go.id` | `/Dashboard` (Monitoring Eksekutif & Analitik) |

---
*&copy; 2026 Kelompok 7 — Kelas I3. Pengembangan Perangkat Lunak Praktik (Agile Pemdigi).*
