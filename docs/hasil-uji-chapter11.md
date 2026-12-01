# Laporan Hasil Uji - Chapter 11 (Pengujian dan Deployment)

Nama: Hanifa Nurul Khaira
NIM: 23367027

## Ringkasan Eksekusi & Pengujian

Pengujian end-to-end dilakukan pada lingkungan produksi cloud dengan mendeploy aplikasi full stack SisaBaik ke layanan Railway (`https://hanifanurulkhaira-sisabaik-api-production-5f53f750.up.railway.app/#/`) dan menghubungkannya ke basis data relasional PostgreSQL cloud pada Neon (`PGSSL=require`).

Layanan Railway digunakan untuk menjalankan server backend Express secara otomatis dari repositori GitHub (`feature/deployment-sisabaik`), mengelola variabel lingkungan produksi, serta memantau status kesiapan kontainer melalui pemeriksaan healthcheck. Server backend Express menyajikan aset produksi frontend Vue 3 sekaligus melayani endpoint REST API pada satu origin konsisten (0.0.0.0:8080). Seluruh alur kesiapan layanan, konektivitas database produksi, autentikasi peran, verifikasi penyedia, serta siklus transaksi diuji langsung pada aplikasi yang telah online.

##  Konfigurasi Cloud, Keamanan Lingkungan & Kesiapan Layanan

- Environment Variables & SSL Database: Memisahkan konfigurasi lokal (`.env`) dan cloud (`.env.cloud`) dari repositori Git, mengatur seluruh variabel produksi (NODE_ENV=production, HOST=0.0.0.0, kredensial Neon, dan JWT_SECRET) pada dashboard Railway, serta mewajibkan koneksi terenkripsi PGSSL=require.

- Healthcheck & Public Networking: Menyelaraskan port runtime aplikasi (0.0.0.0:8080) dengan konfigurasi Public Networking Railway sehingga endpoint /healthz lulus pemeriksaan kesiapan kontainer dan /api/health mengembalikan status success: true dengan database: "connected".

- Penyajian Satu Origin: Aset hasil build frontend Vue dilayani langsung oleh server Express pada domain publik produksi sehingga tidak terjadi kendala CORS maupun mixed content.

## Alur Validasi Deployment, Verifikasi Penyedia & Transaksi Produksi

- Pengujian Otomatis Deployment (`npm run deploy:test`): Memverifikasi kesiapan `/healthz`, konektivitas database pada `/api/health`, ketersediaan halaman utama dan katalog publik, serta validasi penolakan akses pada endpoint terproteksi tanpa menulis data kotor ke database produksi.

- Registrasi & Verifikasi Penyedia Cloud (`npm run penyedia:verifikasi:cloud`): Akun pembeli dan penyedia usaha didaftarkan langsung melalui aplikasi produksi, lalu status peninjauan penyedia diverifikasi melalui skrip cloud sebelum memublikasikan penawaran aktif.

- Siklus Transaksi & Pemulihan Stok Produksi: Pengujian reservasi pesanan pembeli, pembatalan sebelum konfirmasi beserta pemulihan stok otomatis, konfirmasi dan kesiapan pengambilan oleh penyedia, hingga penyelesaian serah terima/pembayaran dan pembaruan metrik dasbor di database Neon.

## Hasil Skenario Pengujian

- Kesiapan Container & Healthcheck Produksi: Endpoint /healthz mengembalikan status 200 OK dan /api/health memastikan koneksi PostgreSQL Neon terhubung dengan baik (database: "connected").

- Validasi Skrip Deployment (deploy:test): Seluruh pemeriksaan otomatis terhadap URL produksi `https://hanifanurulkhaira-sisabaik-api-production-5f53f750.up.railway.app/#/` berhasil dijalankan dan lulus 100% tanpa galat 502 Bad Gateway.

- Akses Publik & Penjagaan Rute Produksi: Pengguna tamu dapat mengakses halaman katalog publik (`/#/`) dengan lancar, sementara akses langsung ke rute privat seperti `/#/pesanan` dan `/#/dashboard` diarahkan otomatis ke halaman login.

- Registrasi & Verifikasi Akun Penyedia di Cloud: Pendaftaran akun pembeli dan penyedia pada web produksi berhasil tersimpan di database Neon, dan akun penyedia berhasil diaktifkan melalui skrip `penyedia:verifikasi:cloud`.

- Publikasi Penawaran & Reservasi Transaksi: Penyedia terverifikasi berhasil menerbitkan penawaran aktif ke katalog produksi, dan pembeli berhasil membuat pesanan yang memotong stok server serta mencatat snapshot harga secara akurat.

- Pembatalan, Penyelesaian & Metrik Dasbor Produksi: Skenario pembatalan pesanan berhasil memulihkan stok satu kali secara konsisten, sedangkan pesanan yang diselesaikan hingga tahap serah terima/pembayaran berhasil memperbarui metrik pendapatan, belanja, penghematan, dan unit tersalurkan pada dasbor.

## Lampiran Dokumentasi Hasil Uji & Terminal

- Tampilan Dashboard & Deploy Logs Railway: Berhasil mendeploy cabang `feature/deployment-sisabaik` ke Railway, menyelaraskan Public Networking pada port `8080`, serta memverifikasi status `Online` dan `healthcheck succeeded`.

- Tampilan Endpoint /api/health & Halaman Utama Produksi: Berhasil mengakses `https://hanifanurulkhaira-sisabaik-api-production-5f53f750.up.railway.app/#/` dan `/api/health` di browser tanpa kendala koneksi.

- Hasil Eksekusi Terminal `npm run deploy:test:` Berhasil menjalankan skrip pengujian deployment otomatis terhadap domain produksi Railway dengan seluruh pemeriksaan lulus.

- Tampilan Autentikasi & Verifikasi Penyedia Cloud: Berhasil menguji registrasi serta login akun pembeli dan penyedia pada aplikasi online, dilanjutkan verifikasi status usaha melalui `npm run penyedia:verifikasi:cloud`.

- Tampilan Pengelolaan Penawaran & Transaksi Produksi: Berhasil menguji publikasi penawaran, pemesanan oleh pembeli, pembatalan dengan pemulihan stok, serta konfirmasi hingga penyelesaian pesanan di lingkungan produksi.

- Tampilan Metrik Dasbor Produksi Akhir: Berhasil memverifikasi pembaruan angka metrik transaksi selesai, penghematan, dan unit tersalurkan pada dasbor setelah seluruh skenario pengujian selesai dijalankan.