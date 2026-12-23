# Aplikasi Penggajian — versi awal gratis

## Isi folder
- `index.html`: aplikasi web, login admin, pemeriksaan role, dan CRUD data pegawai.
- `manifest.json`, `service-worker.js`, `icon.svg`: dukungan instalasi PWA.
- `firestore.rules`: aturan keamanan Firestore.

## Fitur yang sudah aktif
- Login Firebase Authentication.
- Pemeriksaan `users/{UID}.role == "admin"`.
- Tambah, lihat, cari, edit, dan hapus pegawai.
- Tarif gaji harian dapat diubah per pegawai.
- Tarif gaji borongan dan nama satuan dapat diubah per pegawai.

## Upload ke GitHub
1. Ekstrak ZIP di perangkat.
2. Buka repositori GitHub `aplikasi-penggajian`.
3. Upload file dari folder ini ke akar repositori (jangan upload ZIP sebagai pengganti file).
4. Pastikan `index.html`, `manifest.json`, `service-worker.js`, dan `icon.svg` berada di tingkat paling atas.
5. Commit changes. Vercel akan melakukan deployment otomatis.

## Firestore
Pastikan dokumen `users/{UID_ADMIN}` sudah ada dengan field:
- `email` (string)
- `role` (string): `admin`
- `nama` (string)

Jika Rules proyek belum sama, buka Firestore Database > Rules dan pasang isi `firestore.rules`.

## Catatan
- Versi ini merupakan fondasi awal: modul data pegawai dan pengaturan tarif aktif.
- Menu absensi, penggajian otomatis, lembur, penjualan, pengeluaran, laporan, dan akun karyawan belum diaktifkan; akan ditambahkan bertahap.
- Untuk sementara, hanya admin yang dapat mengakses data Firestore. Jangan membuka Rules dengan `allow read, write: if true`.
- Firebase Web API key pada aplikasi web adalah konfigurasi publik; jangan pernah memasukkan password, private key, atau kredensial server ke file ini.
- PWA dapat dipasang dari Chrome saat situs sudah online. Cache offline hanya menyimpan kerangka aplikasi; operasi database tetap membutuhkan internet.
