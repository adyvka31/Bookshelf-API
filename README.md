# 📖 Bookshelf API 📖

**Bookshelf API** adalah sebuah aplikasi backend sederhana untuk mengelola koleksi buku. Proyek ini dibangun sebagai bagian dari kurikulum pembelajaran untuk memahami dasar-dasar pengembangan Web Service atau RESTful API menggunakan **Node.js** dan framework **Hapi**.

## 🚀 Fitur Utama

API ini mendukung operasi CRUD (*Create, Read, Update, Delete*) lengkap untuk entitas buku:

- **Menambah Buku:** Menyimpan data buku baru ke dalam sistem.
- **Menampilkan Seluruh Buku:** Mengambil daftar semua buku dengan filter opsional:
  - Berdasarkan nama (`?name=`).
  - Berdasarkan status sedang dibaca (`?reading=`).
  - Berdasarkan status selesai dibaca (`?finished=`).
- **Menampilkan Detail Buku:** Mengambil data spesifik buku berdasarkan ID.
- **Mengubah Data Buku:** Memperbarui informasi buku yang sudah ada.
- **Menghapus Buku:** Menghapus data buku dari koleksi.

## 🛠️ Teknologi yang Digunakan

- **Runtime:** [Node.js](https://nodejs.org/)
- **Framework:** [@hapi/hapi](https://hapi.dev/) (v21)
- **ID Generation:** [nanoid](https://www.npmjs.com/package/nanoid) (v3)
- **Development Tool:** [Nodemon](https://nodemon.io/)
- **Linter:** [ESLint](https://eslint.org/)

## 📂 Struktur Proyek

Output kode
File README created at /mnt/data/README_Bookshelf_API.md

```text
├── src/
│   ├── books.js      # Penyimpanan data buku (in-memory)
│   ├── handler.js    # Logika bisnis untuk setiap route
│   ├── route.js      # Definisi endpoint API
│   └── server.js     # Konfigurasi dan inisialisasi server Hapi
├── Bookshelf API Test.postman_collection.json # Koleksi pengujian Postman
├── package.json      # Dependensi dan skrip proyek
└── eslint.config.mjs # Konfigurasi ESLint
