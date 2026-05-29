# 📊 Sistem Analisis Penjualan & Superstore Pipeline Sederhana

Project ini adalah program sederhana untuk membuka, merapikan, dan memeriksa data laporan penjualan dari file `Sample - Superstore.csv`. Dibuat menggunakan **Python**, proyek ini memastikan data mentah yang berantakan bisa berubah menjadi tabel yang rapi dan siap untuk dianalisis ke tahap berikutnya.

## 🛠️ Alur Proses (Step-by-Step)

* **Step 1: Memuat Data Mentah (Data Loading)**
  Membaca file dataset secara langsung tanpa mengunci jalur folder komputer tertentu, sehingga kodingannya bisa langsung sukses dijalankan di laptop mana pun.
* **Step 2: Mengatasi Error File (Handling Encoding)**
  Menggunakan penanganan khusus (`encoding='latin1'`) agar Python tidak memunculkan *error* merah saat membaca simbol atau karakter unik tersembunyi di dalam file.
* **Step 3: Merapikan Nama Kolom (Data Cleaning)**
  Mengubah semua nama kolom di tabel menjadi huruf kecil semua dan mengganti spasi menjadi garis bawah (contoh: dari `Order Date` otomatis rapi menjadi `order_date`).
* **Step 4: Memeriksa Ringkasan Data (Data Inspection)**
  Melihat total jumlah baris, kolom, dan memastikan jenis data di setiap kolomnya sudah benar sebelum masuk ke tahap pembuatan grafik/visualisasi.

## ⚙️ Tech Stack

* **Bahasa Pemrograman:** Python
* **Library Utama:** Pandas (Untuk mengolah dan mengatur tabel data)

---

> **Catatan Penulis:** Project sederhana ini dibuat untuk melatih pemahaman saya tentang dasar-dasar pembersihan data (*data cleaning*), mengatasi masalah file yang *error* saat dibuka, serta menyiapkan struktur data yang benar dan sesuai standar.
