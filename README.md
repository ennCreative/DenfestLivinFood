# Panduan Performance Merchant Bank Mandiri - Denfest 2026

## A. Kalau dashboard lama sudah terpasang (update)

Kerjakan berurutan. Data dan PIN Livin' Food yang sudah ada tidak berubah.

1. Buka Spreadsheet > **Ekstensi > Apps Script**. Ganti seluruh isi `Code.gs` dengan yang baru, lalu simpan.
2. Pilih fungsi **setup**, tekan **Jalankan**. Sheet **Admin**, **Livin Merchant**, dan **Riwayat Upload** akan muncul.
3. **Terapkan > Kelola deployment > Edit (ikon pensil) > Versi: Versi baru > Terapkan**. URL tetap sama.
4. Di GitHub, upload `index.html` dan `Admin.html`. Jangan ubah `config.js`.

## B. Kalau belum pernah dipasang

1. Buat Google Spreadsheet baru, buka **Ekstensi > Apps Script**, tempel isi `Code.gs`, simpan, lalu jalankan **setup**.
2. **Terapkan > Deployment baru > Aplikasi web**. Jalankan sebagai: **Saya**. Akses: **Siapa saja**. Salin URL `/exec`.
3. Tempel URL itu di `config.js`, lalu upload `index.html`, `Admin.html`, dan `config.js` ke repo GitHub.
4. **Settings > Pages**, pilih branch **main**, folder **/(root)**, **Save**.

## C. Upload data Livin' Merchant

1. Buka alamat website ditambah `/Admin.html` (huruf A kapital).
2. Isi PIN admin. PIN ada di sheet **Admin**, kolom PIN.
3. Pilih satu atau beberapa file Excel, cek ringkasannya, lalu tekan **Upload**.

Kolom yang dibaca (dicari dari judulnya, bukan dari hurufnya):

| Data | Judul kolom | Posisi di contoh file |
|---|---|---|
| Nama merchant | Merchant Name | O |
| Sales volume | Transaction Amount | K |
| Tanggal | Transaction Date | E |
| Jam | Transaction Time | F |

Aturan hitung:
- Hanya transaksi berstatus **Approved** dan bertanggal **28 sampai 31 Desember 2026** yang dihitung.
- File yang sama atau file lanjutan boleh diupload lagi. Transaksi dikenali dari Retrieval Reference Number, jadi tidak dobel.
- Nama dan nomor akun pelanggan tidak dikirim ke database.
- Salah file: tekan **Hapus** di samping nama merchant, lalu upload file yang benar.

## D. Livin' Food

Alurnya tetap: merchant menekan **Login merchant**, isi PIN, lalu catat setiap pembelian.
