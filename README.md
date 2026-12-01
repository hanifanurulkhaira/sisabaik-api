<i>Developed by Hanifa Nurul Khaira (23367027)</i>

# SisaBaik - Modul Chapter 11 (Pengujian dan Deployment)

Proyek aplikasi web full stack SisaBaik yang mengintegrasikan antarmuka frontend berbasis Vue 3 + Vite dengan server backend REST API berbasis Node.js/Express dan database PostgreSQL cloud (Neon), serta di-deploy ke layanan cloud (Railway). Modul ini berfokus pada konfigurasi lingkungan produksi tanpa mengekspos rahasia di repositori, penyajian aset frontend dan API pada satu host konsisten, pemeriksaan kesehatan layanan (healthcheck), serta validasi deployment dan pengujian alur pengguna di lingkungan produksi.

URL Website : 

https://hanifanurulkhaira-sisabaik-api-production-5f53f750.up.railway.app/#/

Endpoint Healthcheck & API Health: 

https://hanifanurulkhaira-sisabaik-api-production-5f53f750.up.railway.app/healthz

https://hanifanurulkhaira-sisabaik-api-production-5f53f750.up.railway.app/api/health

## Capaian Modul 11 (Deployment Cloud & Pengujian Produksi)

- Konfigurasi Lingkungan Produksi & Keamanan Rahasia: Memisahkan konfigurasi lokal (.env) dan konfigurasi cloud (.env.cloud) dari repositori Git, mengelola environment variables langsung pada dashboard Railway, serta mewajibkan koneksi SSL terverifikasi (PGSSL=require) ke database PostgreSQL Neon.

- Penyajian Aplikasi Terpadu & Healthcheck: Server Express melayani aset produksi frontend sekaligus endpoint REST API pada satu origin (0.0.0.0:8080), dilengkapi endpoint /healthz untuk kesiapan kontainer Railway dan /api/health untuk memverifikasi status koneksi database produksi.

- Validasi Deployment Otomatis (deploy:test): Menyediakan skrip pengujian otomatis terhadap aplikasi online untuk memverifikasi status /healthz, konektivitas database pada /api/health, respons halaman utama, ketersediaan endpoint publik, dan penanganan akses terproteksi tanpa menulis data kotor ke database produksi.

- Verifikasi Penyedia & Pengujian Alur End-to-End di Cloud: Menjalankan verifikasi akun penyedia usaha melalui skrip cloud (penyedia:verifikasi:cloud) serta menguji siklus lengkap pendaftaran akun, publikasi penawaran, reservasi pesanan, pembatalan dan pemulihan stok, penyelesaian pembayaran, hingga pembaruan metrik pada dashboard di lingkungan produksi.

## Struktur Direktori Proyek

- `/scripts`: Berisi skrip utilitas operasional, migrasi database, pengujian deployment (`uji-deployment.js`), verifikasi penyedia cloud, dan pemeriksaan alur transaksi.

- `/src`: Berisi kode sumber server backend Express (`app.js`, `config/`, `controllers/`, `db/pool.js`, `db/transaksi.js`, `middleware/`, `repositories/`, `routes/`, `services/`).

- `/frontend/src/views`: Berisi halaman antarmuka terintegrasi (`KatalogView.vue`, `LoginView.vue`, `RegistrasiView.vue`, `PenyediaView.vue`, `ProfilPenyediaView.vue`, `PesananView.vue`, `DetailPesananView.vue`, `DashboardView.vue`, `InfoView.vue`).

- `/frontend/src/components`: Berisi komponen modular Vue (`FilterPenawaran.vue`, `FormPenawaran.vue`, `KartuPenawaran.vue`, `Ikon.vue`).

- `/frontend/src/router`: Berisi konfigurasi rute aplikasi serta penjagaan akses halaman berdasarkan sesi dan peran pengguna.

- `/frontend/src/lib`: Berisi modul manajemen sesi autentikasi (`sesi.js`), pengiriman form penawaran (`form-penawaran.js`), dan helper tampilan/visual.

- `/frontend/src/assets`: Berisi aset font biner (PlusJakartaSans), ikon SVG, dan ilustrasi kategori makanan.

## Lingkungan & Menjalankan Aplikasi Lokal

Pastikan lingkungan pengembangan menggunakan versi Node.js LTS terbaru dan database PostgreSQL sudah aktif. Gunakan dua terminal terpisah untuk menjalankan backend dan frontend secara bersamaan:

1. Menjalankan Server Backend (Root sisabaik-api - Port 3000):
    
    `npm install`
    `npm run dev`

2. Menjalankan Server Frontend (Direktori frontend - Port 5173):

    `cd frontend`
    `npm install`
    `npm run dev`

3. Build Produksi & Pratinjau Lokal (Direktori frontend):

    `npm run build`
    `npm run preview`
