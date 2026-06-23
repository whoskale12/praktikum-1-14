# Laporan Praktikum Pemrograman Web 2 - Integrasi CodeIgniter 4 & Vue.js

## IDENTITAS MAHASISWA
* **Nama** : Haikal Lukman Nur hakim
* **NIM** : 312410142

---

## Deskripsi Project

Repository ini berisi kumpulan materi, dokumentasi, dan hasil pengerjaan Praktikum Pemrograman Web 2. Fokus utama dari praktikum ini adalah membangun aplikasi web modern berskala *full-stack* menggunakan kombinasi backend framework **CodeIgniter 4** (arsitektur MVC & RESTful API) dan frontend framework **Vue.js** (arsitektur Single Page Application / SPA). Pengembangan dilakukan secara bertahap mulai dari operasi CRUD dasar, manajemen session, relasi basis data, pemrograman asinkronus (AJAX), hingga pengamanan endpoint menggunakan token autentikasi.

---

## Stack Teknologi

* **Backend Framework:** CodeIgniter 4.x
* **Frontend Library/Framework:** Vue.js & JavaScript (ES6+)
* **Environment & Server:** XAMPP for Linux (LAMP Stack)
* **Language:** PHP 8.x
* **Database:** MySQL / MariaDB
* **Asynchronous Request:** AJAX (Fetch API / Axios)

---

## Struktur Direktori Project

```text
app/
 ├── Config      -> Pengaturan global & konfigurasi aplikasi
 ├── Controllers -> Logika penanganan request & arus data
 ├── Filters     -> Middleware / Validasi keamanan akses
 ├── Models      -> Representasi data & query ke database
 └── Views       -> Komponen visual / User Interface (UI)

public/          -> Aset publik (CSS, JS, Images) & entry point index.php
writable/        -> Tempat penyimpanan file log, cache, dan berkas unggahan
tests/           -> Unit testing sistem
