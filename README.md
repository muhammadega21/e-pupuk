# E-Pupuk

> Sistem informasi penjualan pupuk berbasis web untuk mengelola katalog produk, transaksi pelanggan, produksi, pembayaran, dan pengiriman.

[![Technology](https://img.shields.io/badge/Laravel-12-red)](https://laravel.com)
[![Technology](https://img.shields.io/badge/PHP-8.2+-777BB4)](https://www.php.net/)
[![Technology](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC)](https://tailwindcss.com/)

## Overview

E-Pupuk adalah aplikasi e-commerce pupuk yang dikembangkan menggunakan Laravel. Aplikasi ini melayani pembeli melalui katalog produk, keranjang, checkout, dan pemantauan pesanan, sekaligus menyediakan dashboard untuk mengelola data master, produksi, pesanan, pembayaran, dan pengiriman.

## Preview

<!-- Tambahkan tangkapan layar aplikasi di folder docs/images dan aktifkan bagian ini. -->

<!-- ![Application Preview](./docs/images/preview.png) -->

<!-- Live Demo: [Visit Website](https://example.com) -->

## Features

### Publik dan Pelanggan

- Registrasi dan login pengguna.
- Melihat katalog pupuk, produk unggulan, dan detail produk.
- Menambahkan produk ke keranjang dan mengubah jumlah pesanan.
- Checkout dengan ongkir, upload bukti pembayaran, dan pilihan metode pembayaran.
- Halaman konfirmasi pesanan berhasil.
- Data wilayah Indonesia untuk proses checkout.

### Dashboard

- Manajemen peran dan pengguna/karyawan (admin).
- Manajemen pelanggan.
- Manajemen katalog pupuk dan gambar produk.
- Pencatatan produksi yang otomatis menambah stok pupuk.
- Pengelolaan pesanan, pembayaran, dan pengiriman.
- Ekspor/preview laporan produksi dan pesanan dalam format PDF.
- Profil pengguna dan pembaruan kata sandi.
- Tabel interaktif menggunakan DataTables.

## Tech Stack

**Frontend:**

- Blade Templates
- Tailwind CSS 4
- Vite
- JavaScript
- Axios

**Backend:**

- Laravel 12
- PHP 8.2+
- Laravel DomPDF
- Yajra DataTables
- Laravel Tinker
- Laravolt Avatar
- IndoRegion

**Database:**

- MySQL

**Tools:**

- Composer
- Node.js dan npm
- Laravel Artisan

## Getting Started

### Prerequisites

- PHP 8.2 atau lebih baru
- Composer
- Node.js dan npm
- MySQL
- Ekstensi PHP yang umum diperlukan Laravel, termasuk PDO MySQL, Mbstring, OpenSSL, Fileinfo, dan XML

### Installation

1. Clone repository.

    ```bash
    git clone https://github.com/muhammadega21/e-pupuk.git
    ```

2. Masuk ke direktori project.

    ```bash
    cd e-pupuk
    ```

3. Install dependency PHP.

    ```bash
    composer install
    ```

4. Install dependency frontend.

    ```bash
    npm install
    ```

5. Salin file environment.

    ```bash
    cp .env.example .env
    ```

    Pada Windows Command Prompt, gunakan:

    ```bat
    copy .env.example .env
    ```

6. Buat application key.

    ```bash
    php artisan key:generate
    ```

7. Buat database MySQL, misalnya `pupuk`, lalu sesuaikan konfigurasi database pada `.env`.

    ```env
    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=pupuk
    DB_USERNAME=root
    DB_PASSWORD=
    ```

8. Jalankan migrasi dan seeder.

    ```bash
    php artisan migrate --seed
    ```

9. Buat symbolic link storage agar file produk dan bukti pembayaran dapat diakses.

    ```bash
    php artisan storage:link
    ```

10. Jalankan aplikasi.

    Untuk menjalankan server Laravel dan Vite sekaligus:

    ```bash
    composer run dev
    ```

    Jika hanya ingin menjalankan secara terpisah:

    ```bash
    php artisan serve
    npm run dev
    ```

11. Buka aplikasi melalui URL yang ditampilkan, umumnya `http://127.0.0.1:8000`.

## Demo Accounts

Seeder membuat akun berikut:

| Peran     | Email                 | Password    |
| --------- | --------------------- | ----------- |
| Admin     | `admin@gmail.com`     | `admin`     |
| Karyawan  | `karyawan@gmail.com`  | `karyawan`  |
| Pelanggan | `pelanggan@gmail.com` | `pelanggan` |

Akun demo sebaiknya diganti atau dihapus sebelum aplikasi digunakan pada lingkungan produksi.

## Environment Variables

Konfigurasi utama pada `.env`:

| Variable           | Description                                    | Required                 |
| ------------------ | ---------------------------------------------- | ------------------------ |
| `APP_NAME`         | Nama aplikasi                                  | Yes                      |
| `APP_URL`          | URL aplikasi                                   | Yes                      |
| `APP_KEY`          | Key enkripsi Laravel                           | Yes                      |
| `DB_CONNECTION`    | Koneksi database, default MySQL                | Yes                      |
| `DB_HOST`          | Host database                                  | Yes                      |
| `DB_PORT`          | Port database                                  | Yes                      |
| `DB_DATABASE`      | Nama database                                  | Yes                      |
| `DB_USERNAME`      | Username database                              | Yes                      |
| `DB_PASSWORD`      | Password database                              | Sesuai konfigurasi       |
| `SESSION_DRIVER`   | Penyimpanan session, default database          | Yes                      |
| `QUEUE_CONNECTION` | Koneksi queue, default database                | Yes                      |
| `OPENCAGE_API_KEY` | API key OpenCage untuk geocoding alamat ongkir | Untuk perhitungan ongkir |

`OPENCAGE_API_KEY` tidak terdapat pada `.env.example`, sehingga tambahkan secara manual ke `.env` jika fitur perhitungan ongkir menggunakan geocoding akan digunakan:

```env
OPENCAGE_API_KEY=your_opencage_api_key
```

## Project Structure

```text
e-pupuk/
├── app/
│   ├── Http/Controllers/
│   │   ├── Dashboard/
│   │   └── Frontend/
│   ├── Models/
│   └── View/Components/
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
├── public/
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
├── routes/
├── tests/
├── .env.example
├── composer.json
├── package.json
└── README.md
```

## API and Routes

Aplikasi menggunakan route berbasis Laravel dan sebagian besar merupakan route web dengan Blade. Route publik mencakup katalog, detail produk, keranjang, checkout, dan AJAX wilayah/ongkir. Route dashboard membutuhkan autentikasi; manajemen peran dan karyawan dibatasi untuk admin, sedangkan manajemen pelanggan, pupuk, dan produksi dibatasi untuk karyawan.

Daftar route lengkap dapat dilihat melalui:

```bash
php artisan route:list
```

## Database

Database mencakup data pengguna dan profil, peran, wilayah Indonesia, pupuk beserta gambar, produksi, pesanan, detail pesanan, pembayaran, dan pengiriman. Seeder juga membuat wilayah Indonesia dan akun demo.

Untuk memperbarui struktur database:

```bash
php artisan migrate
```

Untuk mengisi ulang data seeder pada database yang telah dikosongkan:

```bash
php artisan migrate:fresh --seed
```

## Testing

Jalankan test PHPUnit:

```bash
php artisan test
```

## Future Improvements

- Menambahkan dokumentasi API jika endpoint REST dipisahkan.
- Menambahkan tangkapan layar aplikasi dan live demo.
- Menyempurnakan validasi dan penanganan pembayaran serta ongkir.
- Menambahkan test otomatis untuk alur checkout, pesanan, dan hak akses.
- Memindahkan konfigurasi kredensial dan akun demo dari data seed untuk lingkungan produksi.

## License

Metadata Composer proyek menggunakan lisensi MIT. Tambahkan file `LICENSE` jika lisensi MIT ingin disertakan secara eksplisit dalam repository.

## Author

**Muhammad Ega Dermawan**

- GitHub: [muhammadega21](https://github.com/muhammadega21)
- Portfolio: [mhdegadermawan.vercel.app](https://mhdegadermawan.vercel.app/)
