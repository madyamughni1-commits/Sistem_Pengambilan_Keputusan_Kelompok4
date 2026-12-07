# Sistem Pendukung Keputusan (SPK) Prioritas Kategori Buku Perpustakaan

Aplikasi web Sistem Pendukung Keputusan (SPK) untuk menentukan prioritas pengadaan kategori buku perpustakaan berdasarkan pola sirkulasi peminjaman menggunakan integrasi metode **K-Means Clustering** dan **Simple Additive Weighting (SAW)**.

## Link Aplikasi Live
- **Website:** [https://madyamughni.alwaysdata.net](https://madyamughni.alwaysdata.net)

## Fitur Utama
- **Autentikasi Multi-Role:** Registrasi dan login untuk pemustaka (pengguna) serta administrator perpustakaan.
- **Pencatatan Transaksi Real-Time:** Pembaruan otomatis frekuensi peminjaman dan sisa stok saat terjadi transaksi peminjaman buku.
- **Klasterisasi K-Means:** Mengelompokkan kategori buku ke dalam tiga tingkat minat pemustaka (*Minat Tinggi*, *Minat Sedang*, dan *Minat Rendah*) menggunakan *Euclidean Distance*.
- **Pemeringkatan SAW & Thresholding:** Menghitung nilai preferensi akhir ($V_i$) berdasarkan kriteria sirkulasi dan skor klaster, lalu mengklasifikasikannya ke dalam status keputusan (*Harus Distok*, *Dipantau*, *Tidak Usah Distok*).
- **Dashboard Admin:** Pengelolaan data kategori buku dan tombol hitung ulang algoritma K-Means & SAW secara otomatis.

## Teknologi yang Digunakan
- **Backend:** PHP (Laravel Framework)
- **Database:** MySQL
- **Frontend:** Blade Template, HTML, CSS, JavaScript

## Instalasi Lokal
1. Clone repositori ini:
   ```bash
   git clone [https://github.com/madyamughni1-commits/Sistem_Pengambilan_Keputusan_Kelompok4.git](https://github.com/madyamughni1-commits/Sistem_Pengambilan_Keputusan_Kelompok4.git)
   cd Sistem_Pengambilan_Keputusan_Kelompok4
