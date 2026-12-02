# Sistem Peminjaman & Pengembalian Buku Perpustakaan Sekolah

Aplikasi web Laravel + MySQL bergaya bookstore modern untuk mengelola peminjaman dan pengembalian buku perpustakaan sekolah. Memiliki dua role (Admin/Petugas & Siswa), REST API (Sanctum) untuk versi Flutter, dan 54 buku nyata yang sudah di-seed sesuai daftar koleksi sekolah.

## Tech Stack

- Laravel (PHP 8.1+)
- MySQL (database)
- Laravel Sanctum (autentikasi token REST API)
- Blade, HTML, CSS, JavaScript (frontend)
- Composer (dependency manager)

## Screenshot

![Beranda Bookstore](./beranda.png)
![Dashboard Admin](./dashboard-admin.png)
![Dashboard Siswa](./dashboard-siswa.png)

## Fitur

**Publik**
- Beranda bookstore (hero, kategori, buku terbaru, testimoni)
- Sidebar slide-out di semua halaman
- Pencarian buku

**Admin/Petugas**
- Dashboard statistik dengan animasi count-up
- CRUD buku dan CRUD anggota
- Input peminjaman (tanggal otomatis)
- Proses pengembalian (denda dihitung otomatis)
- Export laporan PDF/Excel

**Siswa**
- Registrasi dan login
- Katalog buku, pencarian, dan filter kategori
- Detail buku
- Dashboard profil (bio data, notifikasi denda, riwayat peminjaman yang terintegrasi dengan data admin)
- Kirim, ubah, dan hapus testimoni sendiri

**API (untuk Flutter)**
- Autentikasi token (Sanctum)
- Endpoint publik: katalog, kategori, testimoni
- Endpoint siswa: profil, riwayat, testimoni
- Endpoint admin: dashboard, CRUD buku/anggota/transaksi
- Daftar lengkap endpoint ada di `routes/api.php`

## Cara Menjalankan

Folder `vendor/` belum di-generate, jadi jalankan di komputer kamu (butuh PHP 8.1+, Composer, dan MySQL).

1. Masuk ke folder project dan install dependency:
   ```bash
   cd perpus_full
   composer install
   ```
2. Salin file environment dan generate key:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
3. Buat database MySQL bernama `perpustakaan_sekolah`
4. Sesuaikan `.env` jika username/password MySQL bukan default (`root` tanpa password)
5. Jalankan migrasi dan seeder:
   ```bash
   php artisan migrate:fresh --seed
   php artisan storage:link
   ```
6. Jalankan server lokal:
   ```bash
   php artisan serve
   ```
7. Buka `http://127.0.0.1:8000` di browser

Jika Composer memblokir instalasi karena "security advisories" (Composer 2.10+), jalankan dulu:
```bash
composer config policy.advisories.block false
```

## Konfigurasi Bisnis

Atur di file `.env`:
```
DENDA_PER_HARI=1000
LAMA_PINJAM_HARI=7
```

## Akun Demo

- **Admin**: `admin@perpus.sekolah.id` / `password123`
- **Siswa**: `siswa@perpus.sekolah.id` / `password123`

## Struktur Database

7 tabel: `users`, `members`, `categories`, `books`, `transactions`, `testimonials`, dan `personal_access_tokens` (Sanctum).

## Demo Live

[Coba aplikasi di sini](https://perpustakaan.tefarpl.my.id/)

## Catatan

Kolom `cover` buku dan `image` kategori sengaja dibiarkan kosong di seeder. Upload foto sendiri lewat halaman admin (Ubah Buku); field upload untuk kategori bisa ditambahkan nanti.

## Portofolio Lengkap

Lihat portofolio lengkap saya 
di [Edusoft Portfolio](https://buktikarya.id/contributors/anjeli-afifah-darajati)

