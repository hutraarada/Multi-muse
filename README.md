# Muse Multi Windows

Aplikasi desktop gratis untuk Windows 10 dan Windows 11 (x64) yang memungkinkan Anda menjalankan beberapa akun **muse.ai** secara berdampingan dengan sesi yang sepenuhnya terisolasi.

> **Penafian (Disclaimer):**  
> Alat ini bersifat **tidak resmi**, tidak berafiliasi dengan Meta atau Muse, dan ditujukan untuk mengelola akun milik Anda sendiri sesuai ketentuan layanan Muse.

> **Peringatan Keamanan Windows SmartScreen:**  
> Installer dan file `.exe` yang dihasilkan **tidak ditandatangani secara digital (*unsigned*)**. Saat pertama kali dijalankan di Windows, Windows SmartScreen mungkin menampilkan peringatan konfirmasi. Klik **More info** lalu **Run anyway** hanya jika Anda membangun file tersebut sendiri dari kode sumber ini.

---

## Fitur Utama

- **Isolasi Sesi Penuh:** Setiap akun memakai partisi sesi persisten `persist:account-<id>` sehingga cookie dan penyimpanan tidak pernah tercampur.
- **Manajemen Akun Lengkap:** Tambah akun baru, ubah nama tampilan tanpa mengganggu sesi, dan hapus akun dengan konfirmasi (menghapus penyimpanan & cookie sesi agar benar-benar *sign-out*).
- **Navigasi Cepat:** Berpindah akun melalui sidebar gelap berbahasa Indonesia atau pintasan **Ctrl+1** sampai **Ctrl+9**.
- **Kontrol Halaman:** Tombol Mundur, Maju, dan Muat Ulang untuk akun aktif.
- **Gratis & Privat:** Tanpa layanan berbayar, tanpa API key, tanpa telemetri, dan tidak menyimpan kata sandi, cookie, atau token di file konfigurasi lokal.

---

## Cara Build Gratis ke `.exe` (GitHub Actions)

Jika Anda tidak menggunakan komputer Windows, Anda dapat membangun file `.exe` secara gratis melalui GitHub Actions:

1. **Buat repositori GitHub** baru (publik atau privat).
2. **Unggah (*upload*) seluruh isi folder sumber ini** ke branch `main` pada repositori tersebut.
3. **Buka tab Actions** di repositori GitHub Anda.
4. **Jalankan workflow `Build Windows`** secara manual (*Run workflow*) atau otomatis saat *push* ke branch `main`.
5. **Unduh artifact `muse-multi-windows-exe`** setelah proses selesai. Di dalamnya terdapat file installer **NSIS** dan versi **Portable** (`.exe` x64).

---

## Cara Build Lokal di Windows

Pastikan **Node.js 20 atau lebih baru** sudah terpasang di komputer Windows Anda, lalu jalankan perintah berikut di terminal:

```bash
npm install
npm run build:win
```

Hasil build (`.exe` NSIS installer dan portable) akan tersedia di dalam folder `dist/`.

Untuk menjalankan aplikasi dalam mode pengembangan:

```bash
npm start
```

---

## Lisensi

Proyek ini dirilis dengan **Lisensi MIT**. Lihat berkas `LICENSE` untuk detail lengkap.
