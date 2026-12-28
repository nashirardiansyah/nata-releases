# NATA

Aplikasi desktop (macOS dan Windows) untuk menyusun jadwal kuliah dari data Excel Anda.

Repo ini hanya berisi **pemasang** NATA. Unduh dari halaman [Releases](../../releases/latest).

## Unduh

| Sistem | Berkas | Catatan |
|---|---|---|
| macOS (Apple Silicon) | `NATA-1.0.0-arm64.dmg` | macOS 13 atau lebih baru |
| macOS + Asisten | `NATA-Asisten-1.0.0-arm64.dmg` | Sama, dengan Asisten NATA (AI lokal; model 2,4 GB diunduh dari dalam aplikasi) |
| Windows 10/11 64-bit | `NATA Setup 1.0.0.exe` | |

Nama berkas di atas mengikuti rilis yang tersedia; lihat halaman Releases untuk daftar sebenarnya.

## Memasang

**macOS.** Buka berkas `.dmg`, seret NATA ke folder Applications, lalu buka dari Launchpad. NATA belum ditandatangani dengan sertifikat Apple, sehingga pada pembukaan pertama macOS dapat menolak dengan pesan bahwa NATA rusak atau pengembangnya tidak dikenal. Pilih Cancel, buka Terminal, ketik `xattr -cr ` (dengan spasi di akhir), seret NATA dari folder Applications ke jendela Terminal, tekan Enter, lalu buka NATA lagi. Cukup sekali per komputer.

**Windows.** Jalankan berkas pemasang. Bila muncul "Windows protected your PC", klik **More info**, lalu **Run anyway**. Peringatan ini muncul karena pemasang belum ditandatangani dengan sertifikat kode.

## Lisensi

Tersedia lisensi akademik (Education) untuk mahasiswa dan dosen; ajukan di [Portal Lisensi](https://script.google.com/macros/s/AKfycbwLCaJqPzsRf4bFcO1EBy-vP3QVNf3CB6ewvSg53kSRcmWndyIOgk3pVUXga2uEIGgNmg/exec). Setelah dipasang, NATA berjalan dalam mode Demo sampai lisensi diaktifkan. Untuk pemakaian oleh kampus atau lembaga, silakan hubungi kami.

## Belajar

Film pengantar: https://youtu.be/ii3nyWzFyWQ  
Seri video "Belajar NATA" (14 video): https://www.youtube.com/playlist?list=PLT5VtaNC4PXc  
Halaman depan: https://nashirardiansyah.github.io/nata-releases/
Buku panduan dan Bantuan tersedia di dalam aplikasi (tombol Bantuan, atau F1).

## Kontak

nashir.ardiansyah@gmail.com

Hak cipta © M. Nashir Ardiansyah, Ph.D. Kode sumber tidak disertakan di repo ini. Komponen pihak ketiga berlisensi MIT atau Apache; daftarnya ada di dalam aplikasi.
