PAKET APLIKASI PENGGAJIAN + ABSENSI

Upload semua file hasil ekstrak ke akar repositori GitHub, menggantikan file lama:
index.html, manifest.json, service-worker.js, icon.svg, firestore.rules, README.txt.

Fitur aktif:
- Login admin dan pemeriksaan users/{UID}.role = admin.
- Tambah, lihat, cari, edit, hapus pegawai.
- Tarif gaji harian, tarif borongan, dan satuan borongan dapat diedit.
- Absensi: tanggal, pegawai, status Hadir/Terlambat/Izin/Sakit/Alpa, jam masuk/pulang, keterangan.
- Absensi dapat diedit dan dihapus. Satu dokumen per pegawai per tanggal; input ulang tanggal sama memperbarui catatan.

Penting:
- Firestore Rules harus mengizinkan admin. Isi ada di firestore.rules.
- Untuk sekarang hanya admin dapat mengakses data. Jangan gunakan allow read, write: if true.
- Database online memerlukan internet. PWA cache hanya kerangka aplikasi.
- Payroll otomatis, lembur, penjualan, pengeluaran, laporan, dan akun karyawan belum aktif.
