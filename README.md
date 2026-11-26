# SIPD V2 Chrome Extension

Ekstensi Chrome/Chromium (Manifest V3) untuk menarik dan memantau progres input **Nama Perangkat Daerah**, **Batasan Pagu SKPD**, dan **Rincian Belanja** dari aplikasi **SIPD Kemendagri**, lengkap dengan laporan live bergaya **Aurora Bento Glass**, ekspor **Excel/CSV/PNG/PDF**, serta sinkronisasi ke server lokal/NAS.

**Target halaman:**
`https://sipd.kemendagri.go.id/penganggaran/penganggaran/anggaran/cascading`

---

## Fitur Utama

- **Penangkapan Data Otomatis (API & Tabel DOM)**
  Menangkap respons API SIPD secara otomatis (serta fallback pembacaan tabel HTML) dan menyimpannya secara lokal menggunakan IndexedDB.
- **Otomatis 100 Baris per Halaman**
  Mengatur tampilan halaman cascading SIPD ke `100` baris per halaman secara otomatis agar seluruh OPD langsung termuat.
- **Filter Perangkat Daerah Induk & Pembersihan Nama SKPD**
  - Hanya menghitung **Perangkat Daerah induk**; unit SKPD anak (UPTD, Puskesmas, Kelurahan, Bidang, dll.) otomatis disaring.
  - Menghapus kode angka di awal nama perangkat daerah (contoh: `1.02.0.00.0.00.01.0000 DINAS KESEHATAN` → `DINAS KESEHATAN`).
- **Deteksi Tahun Anggaran Dinamis**
  Otomatis membaca tahun anggaran yang sedang aktif pada web SIPD (dari dropdown header `TAHUN`, URL API, maupun data) tanpa tahun hardcoded.
- **Laporan Progres Live (Aurora Bento Glass)**
  - Menampilkan perbandingan **Batasan Pagu SKPD**, **Rincian Belanja**, **Selisih**, **Progres (%)**, **Keterangan** (`Sudah Sesuai`, `Kurang Input`, `Lebih Input`), dan **Status Validasi**.
  - Indikator badge **Stagnan** otomatis untuk OPD yang nilai selisihnya tidak berubah selama ≥ 3 jam.
  - **Muat ulang otomatis** halaman SIPD sesuai interval menit yang dapat diatur.
- **Ekspor Lengkap**
  - **Excel (`.xlsx`) / CSV** dari popup ekstensi.
  - **Cetak / Simpan PDF** (tata letak A4 landscape siap cetak).
  - **Simpan PNG** resolusi tinggi langsung dari halaman laporan.
- **Sinkronisasi Server / NAS**
  Mendukung pengiriman data otomatis maupun manual ke server web lokal/NAS melalui halaman Pengaturan (`src/options.html`).

---

## Struktur Proyek

```text
├── manifest.json          # Konfigurasi Chrome Extension (Manifest V3)
├── icons/                 # Ikon ekstensi (16, 32, 48, 128 px)
├── src/
│   ├── background.js      # Service worker: penyimpanan IndexedDB, alarm auto-reload, sync NAS
│   ├── inject.js          # Interceptor API di MAIN world pada halaman SIPD
│   ├── bridge.js          # Content script: deteksi tahun anggaran, auto 100 baris, scrape DOM
│   ├── popup.html/js/css  # Antarmuka popup ekstensi & ekspor Excel/CSV
│   ├── report.html/js     # Halaman laporan live (tema Aurora Bento Glass, PNG & PDF)
│   ├── options.html/js    # Pengaturan sinkronisasi server/NAS
│   └── lib/
│       ├── db.js          # Wrapper IndexedDB
│       ├── extract.js     # Parser JSON/DOM, deteksi kolom, & builder laporan 3 kolom
│       ├── util.js        # Utilitas angka Indonesia, hash, XML escape
│       └── xlsx.js        # Generator file Excel (.xlsx)
└── tools/                 # Utilitas bantu pengembangan
```

---

## Instalasi

1. Clone atau unduh repositori ini:
   ```bash
   git clone https://github.com/aritimbulay-sys/sipd-V2-chrome-extension.git
   ```
2. Buka `chrome://extensions` (atau `edge://extensions` / `brave://extensions`).
3. Aktifkan **Developer mode** di pojok kanan atas.
4. Klik **Load unpacked** lalu pilih folder repositori ini.

---

## Cara Penggunaan

1. Buka halaman cascading SIPD:
   `https://sipd.kemendagri.go.id/penganggaran/penganggaran/anggaran/cascading`
2. Pastikan tahun anggaran yang diinginkan sudah terpilih di header SIPD.
3. Ekstensi akan otomatis menangkap data saat tabel termuat (ikon ekstensi aktif di halaman cascading).
4. Klik ikon ekstensi untuk:
   - Membuka **Laporan Live** (`report.html`) — cetak PDF, simpan PNG, atau aktifkan muat ulang otomatis.
   - Mengekspor data ke **Excel / CSV**.
5. *(Opsional)* Buka menu **Options / Pengaturan Ekstensi** untuk mengaktifkan sinkronisasi otomatis ke server NAS.

---

## Catatan

- Memerlukan Chrome/Chromium versi **111** ke atas.
- Setelah memperbarui kode ekstensi, klik tombol **Reload** pada `chrome://extensions` lalu muat ulang tab SIPD.
