# Notification API + Web Admin

Backend aplikasi notifikasi kampus yang dikembangkan menggunakan Python Flask, MySQL, Firebase Authentication, dan Firebase Cloud Messaging (FCM).

Project ini dibuat untuk memenuhi tugas pembelajaran Aplikasi Mobile, dengan integrasi antara backend API, dashboard admin berbasis web, database, dan aplikasi Flutter.

## 📌 Deskripsi Project

Aplikasi ini merupakan sistem pengelolaan notifikasi kampus yang memungkinkan admin mengirimkan informasi kepada pengguna melalui Firebase Cloud Messaging (FCM).

Sistem terdiri dari tiga komponen utama:

- **Backend API:** Mengelola request, autentikasi, data pengguna, perangkat, dan notifikasi menggunakan Flask.
- **Web Admin:** Dashboard berbasis browser untuk mengelola pengguna, perangkat, statistik, serta pengiriman notifikasi.
- **Aplikasi Flutter:** Client mobile yang terhubung ke backend menggunakan API dan Firebase Authentication.

## 🚀 Fitur Utama

- Autentikasi pengguna menggunakan Firebase Authentication.
- Pengelolaan data pengguna.
- Registrasi dan pengelolaan perangkat.
- Pengiriman notifikasi menggunakan Firebase Cloud Messaging.
- Riwayat dan kotak masuk notifikasi.
- Dashboard Web Admin.
- Statistik pengguna, perangkat, dan notifikasi.
- REST API dengan format response JSON.
- Database MySQL.
- Proteksi endpoint menggunakan API Key dan Firebase ID Token.

## 🛠️ Teknologi yang Digunakan

| Teknologi | Fungsi |
|---|---|
| Python | Bahasa pemrograman backend |
| Flask | Framework REST API dan Web Admin |
| MySQL | Database aplikasi |
| PyMySQL | Koneksi Python ke MySQL |
| Firebase Authentication | Autentikasi pengguna |
| Firebase Cloud Messaging | Pengiriman notifikasi push |
| HTML, CSS, JavaScript | Tampilan Web Admin |
| Flutter | Aplikasi mobile |
| Postman | Pengujian endpoint API |
| Docker | Alternatif menjalankan aplikasi dan database |

## 📂 Struktur Project

```text
pertemuan10-aplikasi-mobile/
├── routes/
│   ├── admin_api.py
│   ├── mobile_api.py
│   └── web.py
├── screenshots/
├── static/
│   └── api.js
├── templates/
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── app.py
├── auth.py
├── config.py
├── db.py
├── fcm.py
├── responses.py
├── requirements.txt
├── schema.sql
├── seed.sql
└── README.md
```

## ⚙️ Cara Instalasi dan Menjalankan Project

### 1. Clone Repository

```bash
git clone https://github.com/Rayhanihsanf/pertemuan10-aplikasi-mobile.git
```

Masuk ke folder project:

```bash
cd pertemuan10-aplikasi-mobile
```

### 2. Persiapan Database

Pastikan MySQL sudah berjalan melalui Laragon.

Buat database dan import struktur database menggunakan file `schema.sql`.

Jika ingin menggunakan data contoh, import juga file `seed.sql`.

```bash
mysql -u root < schema.sql
mysql -u root < seed.sql
```

### 3. Konfigurasi Environment

Salin file `.env.example` menjadi `.env`.

Windows:

```bash
copy .env.example .env
```

Linux/macOS:

```bash
cp .env.example .env
```

Sesuaikan konfigurasi database, API Key, dan pengaturan Firebase pada file `.env`.

**Catatan:** File `.env` berisi konfigurasi rahasia dan tidak boleh diunggah ke repository publik.

### 4. Persiapan Firebase

Siapkan Firebase Project yang sudah mengaktifkan Firebase Authentication dan Firebase Cloud Messaging.

Backend membutuhkan service account untuk mengakses Firebase Cloud Messaging HTTP v1.

Tempatkan file service account sesuai konfigurasi `SERVICE_ACCOUNT_PATH` pada project.

Jangan mengunggah file service account ke GitHub.

### 5. Instalasi Dependency Python

Buat virtual environment:

```bash
python -m venv venv
```

Aktifkan virtual environment pada Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

Install dependency:

```bash
pip install -r requirements.txt
```

### 6. Jalankan Backend

```bash
python app.py
```

Jika berhasil, backend Flask akan berjalan pada:

```text
http://localhost:5000
```

### 7. Buka Web Admin

Buka browser dan akses:

http://localhost:5000

Masukkan API Key pada dashboard, kemudian simpan konfigurasi untuk menggunakan fitur administrasi.

## 🐳 Menjalankan Menggunakan Docker

Pastikan Docker Desktop sudah berjalan.

Salin file environment:

```bash
copy .env.example .env
```

Sesuaikan konfigurasi pada `.env`, kemudian jalankan:

```bash
docker compose up --build
```

Akses Web Admin:

http://localhost:5000

Untuk menghentikan aplikasi:

```bash
docker compose down
```

## 🔗 Alur Sistem

```text
Admin Web
   |
   | API Key
   v
Flask Backend API
   |
   +------ MySQL Database
   |
   +------ Firebase Cloud Messaging
                    |
                    v
              Mobile Device

Flutter App
   |
   | Firebase ID Token
   v
Flask Backend API
```

## 📡 Endpoint API

### Endpoint Umum

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/health` | Memeriksa status backend |

### Endpoint Web Admin

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/stats` | Melihat statistik |
| GET | `/api/users` | Melihat daftar pengguna |
| PUT | `/api/users/<id>` | Memperbarui pengguna |
| DELETE | `/api/users/<id>` | Menghapus pengguna |
| GET | `/api/prodi` | Melihat data program studi |
| GET | `/api/devices` | Melihat perangkat pengguna |
| DELETE | `/api/devices/<id>` | Menghapus perangkat |
| GET | `/api/notifications` | Melihat notifikasi |
| POST | `/api/notifications` | Membuat dan mengirim notifikasi |

### Endpoint Aplikasi Mobile

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/api/me/login` | Sinkronisasi login pengguna |
| GET | `/api/me` | Mengambil profil pengguna |
| PUT | `/api/me` | Memperbarui profil |
| POST | `/api/me/devices` | Mendaftarkan perangkat |
| DELETE | `/api/me/devices` | Menghapus perangkat |
| GET | `/api/me/notifications` | Mengambil inbox notifikasi |
| PATCH | `/api/me/notifications/<id>/read` | Menandai notifikasi dibaca |
| PATCH | `/api/me/notifications/read-all` | Menandai semua notifikasi dibaca |

## 🖼️ Dokumentasi Screenshot

Screenshot berikut merupakan dokumentasi tampilan dan hasil implementasi aplikasi.

### 1. Dashboard Web Admin

Dashboard digunakan oleh admin untuk melihat informasi dan statistik sistem notifikasi kampus.

![send Web Admin](screenshots/1-send.png)

### 2. Bukti Request & Response API

Dokumentasi ini menampilkan proses pengujian endpoint API menggunakan Postman, mulai dari pengiriman request hingga penerimaan response dalam format JSON. Pengujian dilakukan untuk memastikan endpoint backend dapat berjalan sesuai fungsi yang diharapkan.

![Request & Response](screenshots/2-response.png)

### 3. Manajemen Perangkat

Halaman ini menampilkan perangkat yang terhubung dengan sistem dan digunakan untuk menerima notifikasi.

![device](screenshots/3-devices.png)

### 4. Pengiriman Notifikasi

Admin dapat membuat dan mengirimkan pesan notifikasi kepada pengguna melalui Firebase Cloud Messaging.

![Pengiriman Notifikasi](screenshots/6-notif.png)

### 5. Riwayat Notifikasi

Halaman riwayat digunakan untuk melihat informasi notifikasi yang telah dibuat dan dikirimkan oleh admin.

![Riwayat Notifikasi](screenshots/4-history.png)

> Pastikan nama file gambar di bagian dokumentasi disesuaikan dengan nama file yang tersedia di folder `screenshots`.

## 🔒 Keamanan

- File `.env` tidak boleh diunggah ke repository.
- File Firebase Service Account harus dijaga kerahasiaannya.
- Endpoint Web Admin menggunakan API Key.
- Endpoint Mobile menggunakan Firebase ID Token.
- Password dan token rahasia tidak boleh ditampilkan dalam dokumentasi.

## 📝 Kesimpulan

Project ini mengimplementasikan sistem notifikasi kampus berbasis backend API yang terintegrasi dengan database MySQL, Firebase Authentication, dan Firebase Cloud Messaging.

Dengan adanya Web Admin, pengelolaan pengguna, perangkat, dan pengiriman notifikasi dapat dilakukan secara terpusat. Aplikasi Flutter berperan sebagai client mobile yang menerima informasi melalui sistem backend.


