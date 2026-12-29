STREET PHOTOBOOTH GARUT v3.5 - FULL UI & FITUR LENGKAP

File utama: index.html
Aset web & gambar: assets/ (styles.css, app.js, art.js, qr.js, db.js, img/)
Android project: android/StreetPhotoboothGarut_1_1/ (sudah tersinkron dengan versi v3.5!)

FITUR YANG SUDAH BERJALAN PENUH:
1. Tampilan Pelanggan (Mode Kiosk):
   - Beranda / Welcome dengan ilustrasi Garut Kota Intan, tombol Mulai Foto, Ambil Foto (Scan QR / Kode), Galeri, Harga, Info, dan tombol Admin (terproteksi PIN, default: 2468).
   - Pilih Mode Foto (2x2): Photobooth, Mingle Booth, Event Mode, Studio Mode dengan harga & jumlah jepretan yang bisa diatur admin.
   - Pilih Frame dengan filter kategori dan badge pilihan.
   - Sesi Foto / Kamera: live webcam (depan/belakang), Mode Demo & Upload Foto jika kamera belum aktif, toggle Flash/Timer/Rasio, countdown ring animasi + suara beep/shutter (Web Audio), efek flash, klik thumbnail untuk foto ulang per slot.
   - Preview Hasil Foto: render canvas resolusi tinggi (1080x1920), filter (Original, Warm, Bright, B&W, Vintage, Retro Film), nama pelanggan, ganti frame cepat, toggle watermark.
   - Transaksi (opsional/bisa dimatikan di Pengaturan Sesi): pilihan paket, stepper jumlah cetak, metode Tunai / QRIS / Dana (dengan QR code dinamis), pencatatan otomatis ke laporan.
   - Layar QR Berhasil: QR code SVG offline-ready (pure JS, tanpa CDN), tombol salin tautan, Download Foto (mendukung AndroidBridge MediaStore di tablet Android), Bagikan, Cetak Foto.

2. Panel Admin (Sidebar Tema Gelap Garut Kota Intan):
   - Dashboard Admin: KPI pendapatan/sesi/foto/rata-rata, Grafik Pendapatan 7 Hari Terakhir, Donut Distribusi Mode Foto, Status Perangkat, Aksi Cepat, Sesi Terbaru, Frame Terpopuler.
   - Frame Manager: 12 desain frame khas Garut/Minimal/Event/Spesial, toggle aktif/nonaktif, filter kategori, pencarian, tampilan grid/list, pagination, tambah/edit/duplikat/hapus, plus upload overlay PNG transparan 1080x1920.
   - Kelola Kategori: tambah, edit, hapus kategori frame.
   - Pengaturan Sesi: atur harga & jumlah foto per mode, countdown, rasio, suara, flash, layar transaksi, dan QR Pairing Kamera iPhone (PeerJS).
   - Watermark: aktif/nonaktif, teks kustom, posisi (diagonal/pojok/footer), transparansi, dan live preview canvas.
   - Penyimpanan: penyimpanan foto menggunakan IndexedDB (kapasitas jauh lebih besar dari localStorage), backup & restore JSON, hapus data contoh/demo, muat ulang data contoh, hapus seluruh galeri.
   - Galeri Hasil Foto: KPI, filter mode/tanggal/favorit, pencarian, pilih semua & hapus massal, panel detail foto, unduh/cetak/bagikan QR/favorit/hapus.
   - Transaksi & Laporan: KPI, grafik pendapatan, donut per mode, frame terpopuler, tab Daftar Transaksi / Laporan Ringkas / Laporan Harian, filter mode & metode pembayaran, mode terbanyak, ringkasan periode, dan Export Laporan CSV.
   - Pengaturan Aplikasi: identitas brand, tagline, Instagram, lokasi, base URL QR, nama printer/kamera, ganti PIN admin, tampilan awal (Admin/Kiosk), dan kunci admin.

CATATAN OPERASIONAL:
- Untuk mengizinkan kamera di browser desktop/HP, jalankan melalui http://localhost atau HTTPS (atau melalui APK Android).
- Pada pembukaan pertama, data contoh/demo otomatis dimuat agar grafik dan tabel langsung terisi; gunakan menu Penyimpanan > Hapus Data Contoh saat siap operasional nyata.
- QR Download saat ini membuat tautan berbasis URL yang diatur di Pengaturan Aplikasi (base URL); agar ponsel pelanggan benar-benar mengunduh dari internet, arahkan base URL tersebut ke server/hosting foto Anda.
- Pairing iPhone (PeerJS) memerlukan koneksi internet dan halaman camera.html yang sudah di-deploy ke GitHub Pages.
- Menjalankan web lokal: buka terminal di folder ini lalu jalankan `py -m http.server 8000`, kemudian buka `http://localhost:8000` pada perangkat tersebut. Akses kamera lokal hanya tersedia pada localhost atau HTTPS.
- Agar iPhone dapat dipakai sebagai kamera, deploy `android/StreetPhotoboothGarut_1_1/site/camera.html` ke HTTPS (GitHub Pages boleh), lalu isi URL deploy itu pada Pengaturan Aplikasi > URL Halaman Kamera iPhone. Tablet dan iPhone tetap memerlukan internet untuk layanan signaling PeerJS.
- Frame dari folder `StreetPhotoboothGarut_10_Frame_Designs` disalin ke `assets/frames/` dan aset aplikasi Android. Jangan hapus folder `assets/frames/` saat deploy.
