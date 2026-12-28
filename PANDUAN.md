# Panduan pasang Dashboard Livin' Food Denfest 2026

## A. Database (Google Spreadsheet)

1. Buat Google Spreadsheet baru, beri nama misalnya **DB Livin Food Denfest 2026**.
2. Buka **Ekstensi > Apps Script**. Hapus isi yang ada, tempel seluruh isi `Code.gs`, lalu simpan.
3. Pilih fungsi **setup** di atas, tekan **Jalankan**, lalu izinkan aksesnya. Jika muncul peringatan "Google belum memverifikasi aplikasi ini", pilih **Lanjutan**, lalu lanjutkan ke proyek (ini skrip Anda sendiri).
4. Kembali ke Spreadsheet. Sheet **Merchant** berisi PIN tiap merchant, sheet **Transaksi** masih kosong.
5. Di Apps Script pilih **Terapkan > Deployment baru > Aplikasi web**:
   - Jalankan sebagai: **Saya**
   - Yang memiliki akses: **Siapa saja**
6. Salin URL yang berakhiran `/exec`.

## B. Website (GitHub)

1. Buka `config.js`, tempel URL tadi di antara tanda kutip `API_URL: ""`.
2. Upload `index.html` dan `config.js` ke repo baru.
3. Aktifkan **Settings > Pages > Deploy from a branch > main**.
4. Buka alamat Pages. Pita kuning "Mode contoh" harus sudah hilang. Jika masih ada, `config.js` belum terisi.

Jangan upload PIN atau isi sheet Merchant ke GitHub.

## C. Untuk merchant

1. Buka alamat dashboard, tekan **Login merchant**.
2. Pilih nama (Kini Bali, Mimik Juice, Sruuput Kopi, atau Lucky Croot Time), isi PIN. Login bertahan 5 hari di HP itu.
3. Setiap ada pembelian: ketik nominal atau tekan tombol cepat (+5 rb, +10 rb, dst.), atur jumlah item, lalu **Simpan pembelian**.
4. Salah input: buka **Riwayat**, tekan **Batalkan**, lalu input ulang.
5. No. order dan pembelian yang terlambat diinput: buka **Isi no. order atau ubah waktu**.

## D. Mengelola data

- **Ganti PIN:** ubah kolom PIN di sheet Merchant. Login lama merchant itu langsung keluar.
- **Tambah merchant:** isi satu baris baru di sheet Merchant (ID, nama, PIN), lalu tambahkan ID dan nama yang sama di `index.html`. Code.gs tidak perlu di-deploy ulang.
- **Koreksi angka:** ubah langsung di sheet Transaksi. Dashboard mengikuti dalam sekitar 30 detik.
- **Pembelian yang dibatalkan** tetap tercatat dengan status BATAL dan tidak dihitung.
- **Setelah mengubah Code.gs:** Terapkan > Kelola deployment > Edit > Versi baru. URL tetap sama.
