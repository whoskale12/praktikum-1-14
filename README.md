# Praktikum Pemrograman Web 2 - CodeIgniter 4 & Vue.js


## NAMA  : Muhammad Hafiyainul Yakin Wahid
## NIM   : 312410164

## Deskripsi

Hasil praktikum Pemrograman Web 2 menggunakan Framework CodeIgniter 4 dan Vue.js. Praktikum dilakukan secara bertahap mulai dari pengenalan framework, CRUD, autentikasi, relasi database, AJAX, REST API, hingga autentikasi API.

## Teknologi

* PHP 8.x
* CodeIgniter 4
* MariaDB / MySQL
* JavaScript
* AJAX
* Vue.js
* REST API
* XAMPP Linux

## Struktur Project

```text
app/
 ├── Controllers
 ├── Models
 ├── Views
 ├── Filters
 └── Config

public/
writable/
tests/
```

## Modul Praktikum

### Modul 1 - Instalasi CodeIgniter 4

* Instalasi Framework CodeIgniter 4
* Konfigurasi project
* Menjalankan server development

### Modul 2 - Routing dan Controller

* Pembuatan route
* Pembuatan controller
* Menampilkan halaman dinamis

### Modul 3 - View dan Template

* Pembuatan view
* Passing data dari controller ke view
* Template halaman

<img width="1366" height="768" alt="Screenshot from 2026-05-25 15-11-28" src="https://github.com/user-attachments/assets/294bfb4e-e612-4e86-8f13-d30912d65c17" />



### Modul 4 - Login dan Session

* Form login
* Session user
* Logout

<img width="1366" height="768" alt="Screenshot from 2026-05-25 20-26-07" src="https://github.com/user-attachments/assets/6e559b6d-6cb8-43d3-ac96-4c21008af6a1" />


### Modul 5 - CRUD Artikel

* Tambah artikel
* Edit artikel
* Hapus artikel
* Detail artikel
* Search
* Pagination

  <img width="1366" height="768" alt="Screenshot from 2026-05-25 15-10-38" src="https://github.com/user-attachments/assets/61c64455-4bb7-4dc1-a012-cd2343285b4e" />

<img width="1366" height="768" alt="Screenshot from 2026-05-25 15-09-10" src="https://github.com/user-attachments/assets/927487bf-47ba-48a6-8291-2d3abf0dd8c4" />

<img width="1366" height="768" alt="Screenshot from 2026-05-25 15-10-59" src="https://github.com/user-attachments/assets/2616830c-7f07-4fe1-9a7a-8c25145dccce" />



### Modul 6 - Relasi Database

* Tabel kategori
* Relasi artikel dan kategori
* Menampilkan kategori pada artikel

### Modul 7 - Upload File

* Upload gambar artikel
* Penyimpanan file ke server

### Modul 8 - AJAX

* Menampilkan data menggunakan AJAX
* Delete data menggunakan AJAX

### Modul 9 - AJAX Pagination dan Search

* Pagination tanpa reload halaman
* Pencarian data menggunakan AJAX

### Modul 10 - REST API

* GET
* POST
* PUT
* DELETE

### Modul 11 - Vue.js Dasar

* Component
* Routing sederhana

### Modul 12 - Vue Router

* Navigasi halaman SPA
* Router View

### Modul 13 - API Authentication

* Login API
* Token Authentication

### Modul 14 - Integrasi Frontend dan API

* Konsumsi REST API
* Pengamanan endpoint menggunakan filter

## Cara Menjalankan

1. Clone repository

```bash
git clone <repository-url>
```

2. Install dependency

```bash
composer install
```

3. Konfigurasi database pada:

```text
app/Config/Database.php
```

4. Jalankan server

```bash
php spark serve
```

5. Akses

```text
http://localhost:8080
```
