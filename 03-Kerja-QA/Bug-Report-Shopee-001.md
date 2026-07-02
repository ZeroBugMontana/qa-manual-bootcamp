# TEMPLATE BUG REPORT UNTUK PORTOFOLIO 
 
--- 
**Reporter**: Montana Gurning 
**Tanggal**: 02/07/2026 
 
### 1. Environment 
- **Aplikasi**: Shopee Mobile App + v2.115.x 
- **Platform**: Android 
- **Browser/OS**: Android 14 / Samsung One UI 6.1 
 
### 2. Klasifikasi 
- **Severity**: High [Sebab menghalangi pengguna untuk bertransaksi/mengeluarkan uang] 
- **Priority**: High [Harus segera diperbaiki karena berdampak langsung pada revenue bisnis] 
 
### 3. Deskripsi Bug 
Aplikasi menampilkan error "Koneksi Gagal" dan membatalkan pesanan secara otomatis saat pengguna menekan tombol "Bayar Sekarang" menggunakan metode ShopeePay, meskipun saldo ShopeePay lebih dari cukup. 
 
### 4. Steps to Reproduce 
1. Buka aplikasi Shopee dan masuk ke akun yang memiliki saldo ShopeePay aktif. 
2. Cari produk apa saja, lalu klik "Beli Sekarang". 
3. Masuk ke halaman Checkout. 
4. Pilih Metode Pembayaran > pilih ShopeePay, lalu klik Konfirmasi. 
5. Klik tombol "Buat Pesanan". 
6. Pada halaman PIN ShopeePay, masukkan PIN yang benar. 
7. Klik tombol "Bayar Sekarang". 
 
### 5. Expected Result 
Sistem berhasil memproses pembayaran, saldo ShopeePay terpotong, dan pengguna diarahkan ke halaman "Pesanan Saya - Sedang Dikemas". 
 
### 6. Actual Result 
Sistem memunculkan pop-up error bertuliskan "Koneksi gagal. Silakan coba beberapa saat lagi (Error Code: 500)". Setelah klik OK, status pesanan langsung berubah menjadi "Dibatalkan" secara otomatis oleh sistem, namun saldo ShopeePay tidak berkurang. 
 
### 7. Attachment 
[Link Google Drive/Cloud]: Screenshot_Halaman_Error_500.png 

[Link Google Drive/Cloud]: Screen_Recording_Gagal_Bayar_ShopeePay.mp4 

