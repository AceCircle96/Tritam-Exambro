# Tritam Exambro

Adalah sebuah aplikasi ujian dari sekolah **SMPN 3 Tambun Utara** yang dibuat agar siswa tidak bisa melakukan hal curang seperti membuka aplikasi **AI** dan sebagainya.

<img width="260" alt="Preview Halaman Awal Tritam Exambro" src="preview-1-halaman-awal.png" />

## Download & Tautan Resmi

- **Versi Terbaru:** <img src="https://img.shields.io/github/v/release/AceCircle96/Tritam-Exambro?label=Release&color=5b21b6" alt="Versi Terbaru" /> (~1.76 MB)
- **Halaman Download Resmi:** [exambro.acecircle96.my.id](https://exambro.acecircle96.my.id)
- **Download APK Langsung (GitHub Releases):** [TritamExambro.apk](https://github.com/AceCircle96/Tritam-Exambro/releases/latest/download/TritamExambro.apk)
- **Generator QR Code Pengawas:** [exambro.acecircle96.my.id/qr](https://exambro.acecircle96.my.id/qr/)

## Cara Download & Install

1. **Download file APK** melalui halaman resmi atau link langsung di atas.
   - *Tips:* Jika download macet atau tidak selesai (misalnya di browser **Brave**), tekan dan tahan tombol download lalu pilih **Buka di tab baru** (*Open in new tab*).
   - Jika muncul peringatan *"File mungkin berbahaya"*, pilih **Tetap download** (hal normal untuk semua APK di luar Play Store).
2. **Tunggu hingga selesai & buka file** `TritamExambro.apk` dari notifikasi browser atau folder **Download**.
3. **Izinkan instalasi** dari sumber tidak dikenal jika diminta (cukup sekali).
4. Jika muncul pop-up **Play Protect**, pilih **Detail lainnya → Tetap install** (atau **Pindai aplikasi → Install**).

## Fitur Utama & Keamanan

### Fitur Ujian
1. **Scan QR Code Ujian**: Masuk ke halaman ujian dengan cepat cukup scan QR Code dari pengawas, atau ketik link website ujian secara manual.
2. **Cek Kesiapan HP Otomatis**: Menampilkan indikator status HP di halaman awal (Bluetooth, VPN, dan *USB Debugging*) sebelum siswa memulai ujian.
3. **Status Bar Real-Time & Stopwatch**: Menampilkan stopwatch durasi ujian, persentase baterai HP, status Bluetooth, status Pin, serta tombol **Reload** (dengan konfirmasi) dan tombol **Selesai** (pakai PIN Pengawas).
4. **Whitelist Pintar & Blokir Situs Terlarang**: Otomatis mendukung navigasi Google Form (`forms.gle`, `docs.google.com`, login akun) sekaligus memblokir keras situs AI, YouTube, media sosial, dan link eksternal lainnya.
5. **Mode Layar Penuh (*Immersive Fullscreen*) & Anti-Tombol Back**: Menyembunyikan bar navigasi sistem selama ujian dan menonaktifkan tombol kembali (*Back*).
6. **Auto-Hapus Sesi & Login**: Otomatis membersihkan *cache*, *cookies*, dan sesi login saat ujian diakhiri, sehingga aman untuk perangkat yang digunakan bergantian.
7. **Cek Update Otomatis (Anti-Cache)**: Mengecek versi terbaru langsung dari server dan menyediakan opsi download ulang lewat **Buka di Browser** ke website resmi jika unduhan dalam aplikasi terkendala.

### Sistem Keamanan Berlapis

<img width="260" alt="Preview Layar Terkunci Tritam Exambro" src="preview-3-layar-terkunci.png" />

1. **Wajib Pin Aplikasi (Anti-No Thanks)**: Siswa wajib menyetujui mode *Sematkan Aplikasi (Screen Pinning)*. Jika ditolak atau dilepas, soal ujian otomatis tertutup layar kunci.
2. **Anti-Screenshot & Rekam Layar (`FLAG_SECURE`)**: Mencegah pengambilan screenshot, screen recording, dan menyembunyikan tampilan soal di *Recent Apps*.
3. **Anti-Copy-Paste & Blokir Teks**: Mematikan fitur salin, pilih teks, potong, tempel, dan menu konteks pada soal ujian (kolom jawaban/input tetap bisa diketik normal).
4. **Anti-Floating Window, Anti-Keluar & Alarm Peringatan**: Langsung mengunci layar ujian, membunyikan **alarm keras**, serta mencatat **jumlah dan waktu pelanggaran** jika terdeteksi *pop-up view* / *sidebar*, tarik panel notifikasi, atau pindah aplikasi. Layar hanya bisa dibuka kembali dengan **PIN Pengawas**.
5. **Anti-Split Screen**: Memblokir penggunaan mode layar terbagi (*Multi-Window*).
6. **Deteksi Virtual OS, Emulator & App Cloner**: Mendeteksi dan menolak aplikasi jika dijalankan di dalam VMOS, Parallel Space, Dual Apps, Second Space/Work Profile, AEmulator Plus/QEMU, maupun Emulator PC.
7. **Deteksi Bluetooth/TWS, VPN & USB Debugging**: Otomatis menahan akses ujian apabila Bluetooth/earphone nirkabel menyala, VPN aktif, atau *USB Debugging* (Opsi Pengembang) dalam keadaan aktif.
8. **Anti-Tamper SHA-256**: Memverifikasi tanda tangan digital APK saat dijalankan untuk mendeteksi aplikasi hasil modifikasi/repack. Pengawas dapat memeriksa keasliannya melalui menu **Lihat Fingerprint APK (Anti-Tamper)** di Menu Pengawas.
9. **Proteksi & Kompresi R8/ProGuard**: Kode aplikasi diacak (*obfuscated*) dan dikompres sehingga lebih aman serta ukuran file jauh lebih ringan (~1.76 MB).

## Verifikasi Keaslian APK

Fingerprint **SHA-256** sertifikat rilis resmi:

```text
1401659F8B150FF0B33758BA5812D63C69257F93F3E4BE1BEDDE1BC9FDFE735C
