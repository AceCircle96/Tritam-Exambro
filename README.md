# Tritam Exambro
Adalah sebuah aplikasi ujian dari sekolah SMP 3 Tambun Utara yang dibuat agar siswa tidak bisa melakukan hal curang seperti membuka aplikasi **AI** dan sebagainya.

<img width="260" alt="Preview Halaman Awal Tritam Exambro" src="https://github.com/user-attachments/assets/b5e90f10-b26e-478e-84b7-9a518af11385" />

## Fitur Utama & Keamanan

### Fitur Ujian
1. **Scan QR Code Ujian**: Masuk ke halaman ujian dengan cepat cukup scan QR Code dari pengawas, atau ketik link website ujian secara manual.
2. **Cek Kesiapan HP Otomatis**: Menampilkan indikator status HP di halaman awal (Bluetooth, VPN, dan *USB Debugging*) sebelum siswa memulai ujian.
3. **Status Bar Real-Time & Stopwatch**: Menampilkan stopwatch durasi ujian, persentase baterai HP, status Bluetooth, status Pin, serta tombol **Reload** (dengan konfirmasi) dan tombol **Selesai** (pakai PIN Pengawas).
4. **Whitelist Pintar & Blokir Situs Terlarang**: Otomatis mendukung navigasi Google Form (`forms.gle`, `docs.google.com`, login akun) sekaligus memblokir keras situs AI, YouTube, media sosial, dan link eksternal lainnya.
5. **Mode Layar Penuh (*Immersive Fullscreen*) & Anti-Tombol Back**: Menyembunyikan bar navigasi sistem selama ujian dan menonaktifkan tombol kembali (*Back*).
6. **Auto-Hapus Sesi & Login**: Otomatis membersihkan *cache*, *cookies*, dan sesi login saat ujian diakhiri, sehingga aman untuk perangkat yang digunakan bergantian.

### Sistem Keamanan Berlapis

<img width="260" alt="Preview Layar Terkunci Tritam Exambro" src="https://github.com/user-attachments/assets/2cc3e63e-c616-48fe-aad9-6f7c3388fd3b" />

1. **Wajib Pin Aplikasi (Anti-No Thanks)**: Siswa wajib menyetujui mode *Sematkan Aplikasi (Screen Pinning)*. Jika ditolak atau dilepas, soal ujian otomatis tertutup layar kunci.
2. **Anti-Screenshot & Rekam Layar (`FLAG_SECURE`)**: Mencegah pengambilan screenshot, screen recording, dan menyembunyikan tampilan soal di *Recent Apps*.
3. **Anti-Copy-Paste & Blokir Teks**: Mematikan fitur salin, pilih teks, potong, tempel, dan menu konteks pada soal ujian (kolom jawaban/input tetap bisa diketik normal).
4. **Anti-Floating Window, Anti-Keluar & Alarm Peringatan**: Langsung mengunci layar ujian, membunyikan **alarm keras**, serta mencatat **jumlah dan waktu pelanggaran** jika terdeteksi *pop-up view* / *sidebar*, tarik panel notifikasi, atau pindah aplikasi. Layar hanya bisa dibuka kembali dengan **PIN Pengawas**.
5. **Anti-Split Screen**: Memblokir penggunaan mode layar terbagi (*Multi-Window*).
6. **Deteksi Virtual OS, Emulator & App Cloner**: Mendeteksi dan menolak aplikasi jika dijalankan di dalam VMOS, Parallel Space, Dual Apps, Second Space/Work Profile, AEmulator Plus/QEMU, maupun Emulator PC.
7. **Deteksi Bluetooth/TWS, VPN & USB Debugging**: Otomatis menahan akses ujian apabila Bluetooth/earphone nirkabel menyala, VPN aktif, atau *USB Debugging* (Opsi Pengembang) dalam keadaan aktif.
