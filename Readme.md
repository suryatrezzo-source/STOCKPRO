# STOCKPRO — Manajemen Stok & Kasir (POS)

**Versi:** `v15.66` (`29 Des 2026`)  
**Pengembang:** **SURYO LABS** ([Instagram](https://www.instagram.com/soerya.09))  
**Repositori:** `suryatrezzo-source/STOCKPRO`  
**Hak Cipta:** © 2026 SURYO LABS (*All Rights Reserved*) — lihat [HAK\_CIPTA.md]([https://www.google.com/search?q=./HAK_CIPTA.md](https://github.com/suryatrezzo-source/STOCKPRO/blob/main/Hak%20Cipta.md))

Aplikasi web **single-file HTML** tanpa *build step* untuk pencatatan **Stok Masuk**, **Stok Keluar**, **Stock Opname**, **Stok Mingguan**, serta **POS / Kasir** dengan sinkronisasi cloud (**Database Online Sync** via GitHub REST API).

---

## Fitur Utama

### 1. Halaman Login
- Layar kunci akses lokal bergaya *frosted glass + aurora grid* lengkap dengan logo 3D isometrik, kutipan, tautan **Contact : SURYO LABS**, tombol **Lihat / Sembunyi** sandi, opsi **Ingat saya di perangkat ini**, serta tombol **Keluar** di grup *pill* header bersama **Pengaturan**.
- Kredensial default terkonfigurasi di dalam file aplikasi (*client-side UI lock*; tidak menggantikan autentikasi server).

### 2. Dashboard Ringkas & Interaktif
- **Ringkasan Inventaris (Header Banner Compact):** menampilkan periode aktif, status sinkronisasi cloud, **Omset Hari Ini**, **Omset Bulan Ini**, serta tombol **Update**, **Refresh**, **Grafik**, dan **Lihat Stock Opname →**.
- **Grafik & Analitik Periode:** modal interaktif tanpa library eksternal dengan 3 tampilan:
  - **Stok Masuk vs Keluar** harian (tanggal 1–31)
  - **Top Produk Keluar** (peringkat 8 teratas)
  - **Omset POS Harian** (total, hari puncak, rata-rata per transaksi)
- **Ringkasan Angka Stok (Buka-Tutup):** 4 kartu KPI tersembunyi secara bawaan (**Total Stok Masuk**, **Total Stok Keluar**, **Total Stok Akhir**, dan **Stok Menipis / Kosong**) agar tampilan awal tetap bersih.
- **Menu Fitur Utama:** grid kartu pintas menuju **POS / Kasir**, **Stok Masuk**, **Stok Keluar**, **Stock Opname**, **Stok Mingguan**, **Tambah Produk**, **Export PDF**, dan **Pengaturan**.

### 3. POS / Kasir
- Katalog produk ringkas satu kolom (*scrollable*) dengan pencarian, filter kategori, filter **Hide Stock Kosong**, dan edit harga jual langsung per produk.
- Keranjang kasir otomatis memotong **Stok Keluar** sesuai tanggal aktif, mendukung diskon, metode bayar (**Tunai**, **QRIS**, **Transfer**), tombol nominal cepat (**Uang Pas**, `+10rb`, `+50rb`, `+100rb`), serta input **Outlet Penerima** dan **PIC Penerima**.
- **Foto Bukti Pembelian per Transaksi:** unggah foto bukti beli langsung saat checkout atau lewat **Edit Struk** (otomatis dikompres maks. 720 px JPEG), ditandai ikon `📷` pada riwayat transaksi, dan dapat diketuk untuk diperbesar.
- **Riwayat Transaksi & Struk:** lihat struk, salin teks struk, **Header Struk** kustom, **Edit Struk**, **Batal** transaksi (mengembalikan stok otomatis), serta **Export PDF** laporan POS.

### 4. Manajemen Stok & Laporan
- Tab **Stok Masuk**, **Stok Keluar**, **Stock Opname**, dan **Stok Mingguan** dengan navigasi tanggal real-time mengikuti perangkat.
- Kelola produk & kategori kustom, **Export CSV**, serta **Export PDF** laporan stok dan POS dengan footer `© 2026 SURYO LABS`.

### 5. Pengaturan Minimalis (Semua Bagian Buka-Tutup)
Seluruh bagian di dalam modal **Pengaturan** tampil sebagai kartu *accordion* modern yang tertutup secara bawaan:
1. **Tampilan & Aplikasi:** judul aplikasi/outlet, header & subjudul struk POS, **Warna & Gaya Judul Aplikasi** (17 preset, warna custom, animasi & bayangan), mode terang/gelap, kerapatan tabel, dan **100 pilihan Google Fonts**.
2. **Backup & Restore Data (JSON):** unduh/pulihkan file **`stockpro-data.json`**.
3. **Database Online (Sync):** sinkronisasi via REST API (`GET/PUT Contents`) dengan tombol **Push Update**, **Pull Update**, **Auto-Sync (Debounce 2 Detik)**, serta opsi **Personal Access Token (PAT)** yang disimpan kosong di kode sumber.
4. **Manajemen Data & Reset:** Kelola Kategori, Nolkan Angka, Hapus Semua, dan Reset Bawaan.
5. **Info Penyimpanan:** menampilkan kunci penyimpanan aktif dan jumlah produk tersimpan.
6. **Info Aplikasi & Pengembang:** identitas aplikasi, versi (`v15.66`), pengembang **SURYO LABS**, tautan Instagram, serta panel buka-tutup **Hak Cipta** lengkap sesuai `HAK_CIPTA.md`.

### 6. Antarmuka Modern
- Logo 3D isometrik dengan *favicon SVG* senada.
- Latar belakang **aurora mesh + architectural grid** beranimasi halus yang menyatu dari header hingga footer dengan permukaan kartu *frosted glass*.

---

## Penyimpanan Lokal (`localStorage`) & Migrasi Otomatis

Semua kunci penyimpanan menggunakan awalan **`stockpro_`** dan mengikuti bulan/tahun aktif secara dinamis:

| Kunci | Fungsi |
| :--- | :--- |
| `stockpro_YYYY_MM` | Data produk & stok bulanan (mis. `stockpro_2026_12`) |
| `stockpro_pos_YYYY_MM` | Riwayat transaksi POS & foto bukti pembelian bulanan |
| `stockpro_categories` | Daftar kategori produk |
| `stockpro_settings` | Pengaturan tampilan, font, tema, & header struk |
| `stockpro_github` | Konfigurasi sinkronisasi cloud & status terakhir |
| `stockpro_auth_ok` / `stockpro_auth_persist` | Status sesi login lokal (`sessionStorage` / `localStorage`) |

Data lama dengan awalan `stock_opname_*` maupun `Stock_opname_v14_*` akan otomatis dimigrasikan ke `stockpro_*` saat aplikasi pertama kali dibuka.

---

## Cara Menggunakan & Sinkronisasi Cloud
1. Buka file **`Stock Opname.html`** langsung di browser (desktop maupun ponsel).
2. Masuk melalui halaman **Login** sesuai kredensial yang dikonfigurasi.
3. Untuk sinkronisasi cloud, buka **Pengaturan → Database Online (Sync)**, isi **Username** (`suryatrezzo-source`), **Nama Repository** (`STOCKPRO`), **Branch** (`main`), **Path File JSON** (`stockpro-data.json`), dan **Personal Access Token (PAT)** Anda, lalu klik **Simpan Konfigurasi**.
4. Gunakan tombol **Update** di Dashboard setelah rekap untuk mengunggah perubahan, dan **Refresh** di perangkat lain untuk mengambil data terbaru.

## Catatan Keamanan
- Jangan pernah menuliskan **Personal Access Token (PAT)** langsung ke dalam kode sumber HTML yang dipublikasikan ke repositori. Simpan PAT hanya melalui kolom input **Pengaturan** di perangkat masing-masing.
- Karena aplikasi berjalan sepenuhnya di sisi klien (*client-side*), layar login berfungsi sebagai pengunci antarmuka lokal dan bukan pengganti sistem autentikasi backend.

---
© 2026 **SURYO LABS** • [Instagram](https://www.instagram.com/soerya.09)
