# To Do List / Task Management (Laravel 12)

Tugas Pendahuluan Modul 13 — Pemrograman Web (Ganjil 2026/2027)

## Identitas
- **Nama**: Revo Ardyhansa Susanto
- **NIM**: 103092400047
- **Kelas**: IT-07-01

## Deskripsi Aplikasi
Aplikasi **To Do List / Task Management** berbasis web menggunakan **Laravel 12** dengan arsitektur **MVC (Model, View, Controller)**, **Bootstrap**, dan database **MySQL**. Aplikasi ini mendukung operasi **CRUD** (*Create, Read, Update, Delete*):
- Menambahkan tugas baru (`Create`)
- Melihat daftar tugas (`Read`)
- Mengubah tugas dan statusnya (`pending` / `completed`) (`Update`)
- Menghapus tugas (`Delete`)

## Cara Menjalankan Proyek
1. Clone repository ini, lalu masuk ke folder proyek:
   ```bash
   cd task-management
   ```
2. Install dependensi Composer:
   ```bash
   composer install
   ```
3. Salin file `.env.example` menjadi `.env` dan generate application key:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Buat database baru di phpMyAdmin dengan nama **`task_management`**, lalu sesuaikan konfigurasi database pada file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=task_management
   DB_USERNAME=root
   DB_PASSWORD=
   ```
5. Jalankan migrasi database:
   ```bash
   php artisan migrate
   ```
6. Jalankan server lokal Laravel:
   ```bash
   php artisan serve
   ```
7. Buka `http://127.0.0.1:8000` di browser.

## Screenshot Pengujian
> *Tambahkan screenshot hasil pengujian fitur Create, Read, Update, dan Delete di sini.*
