# Laporan Praktikum Pemrograman Web 2 - Integrasi CodeIgniter 4 & Vue.js

## IDENTITAS MAHASISWA
* **Nama** : Haikal Lukman Nur Hakim
* **NIM** : 312410142

---

## Deskripsi Project

Repository ini berisi kumpulan materi, dokumentasi, dan hasil pengerjaan Praktikum Pemrograman Web 2. Fokus utama dari praktikum ini adalah membangun aplikasi web modern berskala *full-stack* menggunakan kombinasi backend framework **CodeIgniter 4** (arsitektur MVC & RESTful API) dan frontend framework **Vue.js** (arsitektur Single Page Application / SPA). Pengembangan dilakukan secara bertahap mulai dari operasi CRUD dasar, manajemen session, relasi basis data, pemrograman asinkronus (AJAX), hingga pengamanan endpoint menggunakan token autentikasi.

---

## Recap Project
### Modul 1 – 
Instalasi CodeIgniter 4 Pada modul pertama dilakukan instalasi framework CodeIgniter 4 sebagai dasar pengembangan aplikasi web. Tahapan yang dilakukan meliputi instalasi framework menggunakan Composer, konfigurasi lingkungan kerja, serta pengenalan struktur folder yang terdapat pada CodeIgniter 4. Hasil yang dicapai: • Framework CodeIgniter 4 berhasil diinstal. • Aplikasi dapat dijalankan menggunakan perintah php spark serve. • Memahami struktur folder seperti Controllers, Models, Views, Config, dan Public. 
### Modul 2 – 
Routing dan Controller Modul ini membahas pembuatan route dan controller sebagai penghubung antara URL dengan logika aplikasi. Route digunakan untuk menentukan alamat URL yang dapat diakses oleh pengguna. Hasil yang dicapai: • Membuat route baru pada file Routes.php. • Membuat controller untuk menangani request. • Menampilkan halaman melalui controller. • Memahami konsep MVC (Model View Controller).
### Modul 3 – 
View dan Template Pada modul ini dilakukan pembuatan halaman antarmuka menggunakan View. Data dari controller dikirim ke view untuk ditampilkan kepada pengguna. Hasil yang dicapai: • Membuat file view. • Menampilkan data dinamis pada halaman web. • Menghubungkan controller dengan view. • Menerapkan tampilan halaman yang lebih terstruktur. 
### Modul 4 – 
Sistem Login dan Session Modul ini membahas implementasi autentikasi pengguna menggunakan form login dan session. Sistem login digunakan untuk membatasi akses ke halaman tertentu. Hasil yang dicapai: • Membuat form login. • Membuat model pengguna (UserModel). • Implementasi proses autentikasi. • Menyimpan data login menggunakan session. • Menambahkan fitur logout. 
### Modul 5 – 
CRUD Artikel Pada modul ini dibuat fitur CRUD (Create, Read, Update, Delete) untuk mengelola data artikel. Selain itu ditambahkan fitur pencarian dan pagination. Hasil yang dicapai: • Menambah data artikel. • Menampilkan daftar artikel. • Mengubah data artikel. • Menghapus data artikel. • Menambahkan fitur pencarian artikel. • Menambahkan pagination untuk menampilkan data secara bertahap.
### Modul 6 – 
Relasi Database (Artikel dan Kategori) Pada modul ini dilakukan normalisasi database dengan membuat tabel kategori dan menghubungkannya dengan tabel artikel menggunakan relasi foreign key. Hasil yang dicapai: • Membuat tabel kategori. • Menambahkan kolom id_kategori pada tabel artikel. • Membuat KategoriModel. • Menampilkan kategori pada form tambah dan edit artikel. • Menampilkan nama kategori pada daftar artikel. • Mengimplementasikan relasi artikel dan kategori menggunakan JOIN. 
### Modul 7 – 
Upload File dan Gambar Pada modul ini dipelajari cara melakukan upload file ke server menggunakan CodeIgniter 4. File yang diunggah akan disimpan pada folder tertentu dan informasi file disimpan dalam database. Hasil yang dicapai: • Membuat form upload gambar. • Memvalidasi file yang diunggah. • Menyimpan file ke direktori server. • Menampilkan gambar pada halaman artikel. • Menyimpan nama file ke database. 
### Modul 8 – 
AJAX Modul ini membahas penggunaan AJAX untuk meningkatkan interaktivitas aplikasi tanpa melakukan reload halaman. Hasil yang dicapai: • Mengambil data menggunakan AJAX. • Menampilkan data secara dinamis. • Menghapus data menggunakan AJAX. • Mengirim dan menerima data dalam format JSON.
### Modul 9 – 
AJAX Search dan Pagination Pada modul ini fitur pencarian dan pagination dikembangkan menggunakan AJAX sehingga proses pencarian dan perpindahan halaman menjadi lebih cepat. Hasil yang dicapai: • Pencarian data secara real-time. • Pagination tanpa reload halaman. • Menampilkan data hasil pencarian secara dinamis. • Meningkatkan pengalaman pengguna. 
### Modul 10 – 
REST API Pada modul ini dibuat layanan REST API menggunakan CodeIgniter 4 untuk memungkinkan pertukaran data dengan aplikasi lain. Hasil yang dicapai: • Membuat endpoint GET. • Membuat endpoint POST. • Membuat endpoint PUT. • Membuat endpoint DELETE. • Menghasilkan output JSON. • Menguji API menggunakan Postman. 
### Modul 11 – 
Dasar Vue.js Pada modul ini diperkenalkan framework Vue.js sebagai frontend modern untuk membangun antarmuka pengguna yang interaktif. Hasil yang dicapai: • Membuat project Vue.js. • Membuat component Vue. • Menggunakan data binding. • Menampilkan data secara dinamis.
### Modul 12 – 
Vue Router Pada modul ini dibuat navigasi Single Page Application (SPA) menggunakan Vue Router. Hasil yang dicapai: • Membuat route frontend. • Membuat halaman Home. • Membuat halaman Artikel. • Membuat halaman About. • Membuat halaman Login. • Navigasi antar halaman tanpa reload browser. 
### Modul 13 – 
API Authentication Pada modul ini dibuat sistem autentikasi untuk REST API menggunakan token. Hasil yang dicapai: • Membuat endpoint login API. • Membuat token autentikasi. • Membatasi akses endpoint tertentu. • Membuat filter autentikasi API. • Mengamankan data dari akses tidak sah. 
### Modul 14 – 
Integrasi Frontend dan Backend Pada modul terakhir dilakukan integrasi antara frontend Vue.js dengan backend CodeIgniter 4 melalui REST API. Hasil yang dicapai: • Menghubungkan Vue.js dengan REST API. • Menampilkan data dari API ke frontend. • Mengirim data dari frontend ke backend. • Mengimplementasikan autentikasi API pada frontend. • Membuat aplikasi berbasis client-server yang terintegrasi.Kesimpulan Praktikum Pemrograman Web 2 memberikan pemahaman mengenai pengembangan aplikasi web modern menggunakan framework CodeIgniter 4 dan Vue.js. Dimulai dari instalasi framework, pembuatan CRUD, pengelolaan database, autentikasi pengguna, penggunaan AJAX, pembuatan REST API, hingga integrasi frontend dan backend. Melalui praktikum ini diperoleh pemahaman mengenai konsep MVC, pengembangan API, Single Page Application (SPA), serta implementasi aplikasi web yang lebih terstruktur dan modern.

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
