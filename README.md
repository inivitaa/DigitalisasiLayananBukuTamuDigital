# Dalista - Sistem Informasi Buku Tamu & Pelacakan Layanan

**Dalista** adalah aplikasi berbasis web yang dibangun menggunakan framework **Laravel** untuk mendigitalisasi proses pendaftaran tamu, pelacakan status antrean/kunjungan berbasis token, penjadwalan layanan, serta survei kepuasan pengunjung pada instansi Dinas Tenaga Kerja (Disnaker).

## ✨ Fitur Utama

### 👤 Halaman Pengunjung (Tamu)
* **Pendaftaran Tamu Online (`/form`):** Pengisian data kunjungan secara mandiri beserta pemilihan bidang tujuan dan jenis layanan.
* **Cek Status Kunjungan (`/status`):** Fitur pelacakan progres pengajuan atau jadwal kunjungan menggunakan kode **Token** unik, lengkap dengan fitur pemulihan token (`/lupa-token`).
* **Survei Kepuasan Masyarakat (`/survey`):** Formulir penilaian kepuasan layanan bagi pengunjung yang telah selesai dilayani.

### 🛡️ Dashboard Admin
* **Manajemen Tamu & Penjadwalan:** Mengelola daftar tamu masuk, melihat detail pengajuan, mengatur jadwal kedatangan, serta memperbarui status kunjungan (*Dijadwalkan*, *Datang*, hingga *Selesai*).
* **Manajemen Layanan & Bidang:** Pengelolaan data master untuk daftar bidang tujuan dan jenis layanan instansi.
* **Laporan & Export Data:** Rekapitulasi data kunjungan dan hasil survei kepuasan yang dapat diunduh langsung ke format **PDF** dan **CSV/Excel**.
* **Manajemen Akun Admin:** Fitur registrasi admin, pengelolaan profil, dan pembaruan kata sandi.

## 🛠️ Teknologi yang Digunakan
* **Backend:** PHP 8.3, Laravel
* **Frontend:** Blade Template, Tailwind CSS, JavaScript
* **Database:** MySQL

## 🚀 Cara Menjalankan Proyek (Lokal)
1. Clone repositori ini:
   ```bash
   git clone https://github.com/inivitaa/Dalista_Laravel.git
   ```
2. Masuk ke direktori proyek dan install dependensi:
   ```bash
   cd Dalista_Laravel
   composer install
   ```
3. Salin file `.env.example` menjadi `.env` dan buat *application key*:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Atur konfigurasi database pada file `.env`, lalu jalankan migrasi:
   ```bash
   php artisan migrate
   ```
5. Jalankan server pengembangan lokal:
   ```bash
   php artisan serve
   ```
