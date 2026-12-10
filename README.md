# Tritam Exambro
Adalah sebuah aplikasi ujian dari sekolah SMP 3 Tambun Utara yang di buat agar siswa tidak bisa melakukan hal curang seperti membuka aplikasi **AI** dan sebagainya
<img width="540" height="1100" alt="Code_Generated_Image" src="https://github.com/user-attachments/assets/b5e90f10-b26e-478e-84b7-9a518af11385" />

## Fitur Utama & Keamanan

### Fitur Ujian
1. **Scan QR Code Ujian**: Masuk ke halaman ujian dengan cepat cukup scan QR Code dari pengawas, atau ketik link website ujian secara manual.
2. **Status Bar Real-Time**: Menampilkan jam detik berjalan, persentase baterai HP, status Bluetooth, dan status Pin langsung di bagian atas layar ujian.
3. **Whitelist Domain**: Siswa hanya bisa mengakses domain website ujian yang diizinkan (link keluar atau popup eksternal otomatis diblokir).
4. **Anti-Tombol Back**: Menonaktifkan tombol kembali (*Back*) selama ujian berlangsung.

### Sistem Keamanan Berlapis
<img width="540" height="1100" alt="Code_Generated_Image (1)" src="https://github.com/user-attachments/assets/2cc3e63e-c616-48fe-aad9-6f7c3388fd3b" />

1. **Wajib Pin Aplikasi (Anti-No Thanks)**: Siswa wajib menyetujui mode *Sematkan Aplikasi (Screen Pinning)*. Jika ditolak atau dilepas, soal ujian otomatis tertutup layar kunci.
2. **Anti-Screenshot & Rekam Layar (`FLAG_SECURE`)**: Mencegah pengambilan screenshot, screen recording, dan menyembunyikan tampilan soal di *Recent Apps*.
3. **Anti-Copy-Paste & Blokir Teks**: Mematikan fitur salin, pilih teks, potong, tempel, dan menu konteks pada soal ujian (kolom jawaban/input tetap bisa diketik normal).
4. **Anti-Floating Window & Anti-Keluar Aplikasi**: Langsung mengunci layar ujian jika terdeteksi jendela mengambang (*pop-up view* / *sidebar*), tarik panel notifikasi, atau pindah aplikasi. Layar hanya bisa dibuka kembali dengan **PIN Pengawas**.
5. **Anti-Split Screen**: Memblokir penggunaan mode layar terbagi (*Multi-Window*).
6. **Deteksi Virtual OS & App Cloner**: Mendeteksi dan menolak aplikasi jika dijalankan di dalam VMOS, Parallel Space, Dual Apps, Second Space/Work Profile, maupun Emulator PC.
7. **Deteksi Bluetooth/TWS, VPN & USB Debugging**: Otomatis menahan akses ujian apabila Bluetooth/earphone nirkabel menyala, VPN aktif, atau *USB Debugging* (Opsi Pengembang) dalam keadaan aktif.
