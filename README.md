# Maulana E-Office

Aplikasi manajemen e-office berbasis web yang dibangun dengan **Laravel 11** dan **Vite**. Sistem ini dirancang untuk mengelola surat masuk/keluar, perjalanan dinas, rapat, dan tugas-tugas kerja di lingkungan organisasi.

## 📋 Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Teknologi](#teknologi)
- [Prasyarat](#prasyarat)
- [Instalasi](#instalasi)
- [Konfigurasi Database](#konfigurasi-database)
- [Menjalankan Aplikasi](#menjalankan-aplikasi)
- [Struktur Proyek](#struktur-proyek)
- [Screenshot](#screenshot)
- [Pengguna Default](#pengguna-default)
- [Lisensi](#lisensi)

## 🚀 Fitur Utama

- **Manajemen Surat Masuk & Keluar**: Pencatatan dan pelacakan surat dengan verifikasi
- **Perjalanan Dinas (SPPD)**: Manajemen surat perintah perjalanan dinas dengan laporan dan verifikasi
- **Manajemen Rapat**: Pembuatan dan pengelolaan jadwal rapat serta presensi peserta
- **Luaran Tugas**: Pencatatan hasil kerja dengan bobot dan status verifikasi
- **Manajemen User & Role**: Sistem role-based access control (RBAC) dengan Spatie Permission
- **Presensi**: Pencatatan presensi harian dan presensi rapat
- **Logs Kegiatan**: Pencatatan log aktivitas pengguna
- **Breadcrumbs**: Navigasi breadcrumb untuk kemudahan navigasi

## 🛠️ Teknologi

### Backend
- **Laravel 11.9** - PHP Framework
- **MySQL/MariaDB** - Database
- **Spatie Permission 6.9** - Role & Permission Management
- **PHPOffice/PHPWord** - Word Document Generation

### Frontend
- **Vite 5.0** - Build Tool
- **Axios** - HTTP Client
- **Bootstrap/Tailwind** (sesuai konfigurasi)

### Development Tools
- **Laravel Sail** - Docker development environment
- **PHPUnit 11** - Testing framework
- **Laravel Pint** - Code style fixer
- **Faker** - Fake data generation

## 📦 Prasyarat

- PHP >= 8.2
- Composer
- MySQL/MariaDB
- Node.js & npm
- XAMPP (atau web server lainnya)

## 🔧 Instalasi

### 1. Clone Repository
```bash
git clone https://github.com/lana-techn/Laravel-Web-Office.git
cd "Maulana E-Office"
```

### 2. Install Dependencies PHP
```bash
composer install
```

### 3. Setup Environment
```bash
cp .env.example .env
php artisan key:generate
```

### 4. Install Dependencies JavaScript
```bash
npm install
```

### 5. Konfigurasi Database

Edit file `.env` dan sesuaikan dengan konfigurasi database Anda:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laraveleoffice
DB_USERNAME=root
DB_PASSWORD=
```

## 💾 Konfigurasi Database

### Opsi 1: Menggunakan Database Seeder
```bash
php artisan migrate:fresh --seed
```

### Opsi 2: Menggunakan SQL File
```bash
mysql -u root laraveleoffice < laraveleoffice.sql
```

## 🏃 Menjalankan Aplikasi

### 1. Jalankan Development Server Laravel
```bash
php artisan serve
```

Aplikasi akan berjalan di: `http://localhost:8000`

### 2. Jalankan Vite Development Server (di terminal terpisah)
```bash
npm run dev
```

### 3. Build untuk Production
```bash
npm run build
```

## 📁 Struktur Proyek

```
Maulana E-Office/
├── app/
│   ├── Http/
│   │   ├── Controllers/     # Request handlers
│   │   └── Requests/        # Form request validation
│   ├── Models/              # Eloquent models
│   │   ├── User.php
│   │   ├── SuratMasuk.php
│   │   ├── SuratKeluar.php
│   │   ├── PerjalananDinas.php
│   │   ├── Rapat.php
│   │   ├── LuaranTugas.php
│   │   └── ...
│   └── Providers/
├── database/
│   ├── migrations/          # Database migrations
│   ├── seeders/             # Database seeders
│   │   ├── DatabaseSeeder.php
│   │   ├── UserSeeder.php
│   │   ├── SuratMasukSeeder.php
│   │   └── ...
│   └── factories/           # Model factories
├── resources/
│   ├── views/              # Blade templates
│   ├── css/                # Stylesheet
│   └── js/                 # JavaScript files
├── routes/
│   ├── web.php             # Web routes
│   ├── api.php             # API routes
│   └── breadcrumbs.php     # Breadcrumb routes
├── config/
│   ├── app.php
│   ├── database.php
│   ├── permission.php      # Permission configuration
│   └── ...
├── public/                 # Publicly accessible files
├── storage/                # Logs, cache, uploads
├── tests/                  # Unit & feature tests
├── vendor/                 # Composer dependencies
├── .env.example            # Environment template
├── composer.json           # PHP dependencies
├── package.json            # JavaScript dependencies
├── vite.config.js          # Vite configuration
└── artisan                 # Laravel CLI

```

## 📸 Screenshot

### Dashboard
![Dashboard](assets/Screenshot%202025-11-27%20at%2016.36.40.png)

### Surat Masuk
![Surat Masuk](assets/Screenshot%202025-11-27%20at%2016.45.17.png)

### Surat Keluar
![Surat Keluar](assets/Screenshot%202025-11-27%20at%2016.45.27.png)

### Perjalanan Dinas
![Perjalanan Dinas](assets/Screenshot%202025-11-27%20at%2016.45.37.png)

### Rapat
![Rapat](assets/Screenshot%202025-11-27%20at%2016.46.05.png)

### Luaran Tugas
![Luaran Tugas](assets/Screenshot%202025-11-27%20at%2016.46.21.png)

### Presensi
![Presensi](assets/Screenshot%202025-11-27%20at%2016.48.37.png)

## 👥 Pengguna Default

Setelah menjalankan seeder, Anda dapat login dengan akun berikut:

### Supervisor
- **Email**: `supervisorak@gmail.com`
- **Password**: `password`
- **Peran**: Supervisor Akademik dan Kemahasiswaan

atau

- **Email**: `supervisorsdm@gmail.com`
- **Password**: `password`
- **Peran**: Supervisor Sumberdaya

### Admin
- **Email**: `sekretaris@gmail.com`
- **Password**: `password`
- **Peran**: Sekretaris

- **Email**: `pengelolakeuangan@gmail.com`
- **Password**: `password`
- **Peran**: Pengelola Keuangan

- **Email**: `pengadministrasipersuratan@gmail.com`
- **Password**: `password`
- **Peran**: Pengadministrasi Persuratan

## 📚 Model & Relationships

### User
- Memiliki role dan permission (Spatie)
- Terhubung ke Unit Kerja dan Jabatan
- Dapat memiliki supervisor

### SuratMasuk / SuratKeluar
- Memiliki verifikasi
- Terhubung ke User (pengguna terkait)

### PerjalananDinas
- Memiliki laporan perjalanan dinas
- Memiliki verifikasi laporan

### Rapat
- Memiliki presensi peserta
- Terhubung ke pengguna

### LuaranTugas
- Memiliki verifikasi
- Memiliki log kegiatan

## 🔐 Roles & Permissions

### Roles
- **Supervisor** - Dapat merevisi dan melihat surat
- **Sekretaris** - Dapat membuat rapat
- **Pengelola Keuangan** - Dapat membuat SPPD (Surat Perintah Perjalanan Dinas)
- **Pengadministrasi Persuratan** - Dapat membuat surat, melihat surat, dan membuat arsip surat

### Permissions
- `revisi` - Revisi dokumen
- `buat rapat` - Membuat rapat
- `buat sppd` - Membuat surat perintah perjalanan dinas
- `buat surat` - Membuat surat
- `lihat surat` - Melihat surat
- `buat arsip surat` - Membuat arsip surat

## 🚨 Catatan Penting

- **LuaranTugasSeeder** saat ini **dinonaktifkan** karena membutuhkan akses ke API eksternal (`anjab-abk.test`) yang tidak tersedia. Aktifkan kembali di `database/seeders/DatabaseSeeder.php` ketika API sudah tersedia.
- Pastikan folder `storage/logs/` dan `storage/app/` memiliki permission write yang tepat
- Gunakan `php artisan migrate:fresh` dengan hati-hati karena akan menghapus semua data

## 📝 Database Seeders

| Seeder | Deskripsi | Status |
|--------|-----------|--------|
| UnitKerjaSeeder | Membuat unit kerja organisasi | ✅ Aktif |
| JabatanSeeder | Membuat data jabatan | ✅ Aktif |
| UserSeeder | Membuat user dan role/permission | ✅ Aktif |
| IpSeeder | Membuat data IP login | ✅ Aktif |
| RapatSeeder | Membuat data rapat | ✅ Aktif |
| SuratKeluarSeeder | Membuat data surat keluar | ✅ Aktif |
| SuratMasukSeeder | Membuat data surat masuk | ✅ Aktif |
| LuaranTugasSeeder | Membuat data luaran tugas | ❌ Nonaktif |
| PerjalananDinasSeeder | Membuat data perjalanan dinas | ✅ Aktif |

## 🤝 Kontribusi

Untuk kontribusi, silakan buat pull request atau buka issue di GitHub.

## 📄 Lisensi

MIT License - Aplikasi ini dilisensikan di bawah MIT License. Lihat file LICENSE untuk detail lebih lanjut.

## 📧 Kontak & Support

Untuk pertanyaan atau support, silakan hubungi tim pengembang atau buat issue di repository GitHub.

---

**Repository**: [lana-techn/Laravel-Web-Office](https://github.com/lana-techn/Laravel-Web-Office)  
**Last Updated**: November 27, 2025
