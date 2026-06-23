# Laporan Praktikum Pemrograman Web Lanjut - Integrasi CI4 & Vue.js

## IDENTITAS MAHASISWA
* **Nama** : Haikal Lukman Nur Hakim
* **NIM** : 312410142

---

## Ringkasan Project

Repository ini berisi kumpulan tugas dan hasil praktikum mata kuliah Pemrograman Web 2. Fokus utama dari pembelajaran ini adalah membangun aplikasi web modern menggunakan kombinasi framework backend **CodeIgniter 4** dan frontend framework **Vue.js**, mencakup pengembangan arsitektur MVC, implementasi RESTful API, hingga konsep Single Page Application (SPA).

## Stack Teknologi

* **Backend Framework:** CodeIgniter 4.x
* **Frontend Library/Framework:** Vue.js & JavaScript (ES6+)
* **Environment & Server:** XAMPP for Linux (LAMP Stack)
* **Language:** PHP 8.x
* **Database:** MySQL / MariaDB
* **Asynchronous Request:** AJAX (Fetch/Axios)

---

## Pohon Direktori (Struktur Folder)

```text
app/
 ├── Config      -> Pengaturan global aplikasi
 ├── Controllers -> Logika pengendali request
 ├── Filters     -> Middleware / Validasi akses
 ├── Models      -> Representasi & manipulasi data database
 └── Views       -> Komponen visual / User Interface

public/          -> Aset publik (CSS, JS, Images) & index.php
writable/        -> Tempat penyimpanan log, cache, dan upload file
tests/           -> Unit testing aplikasi
