 
## 1. Test Case itu Apa? 
**Test Case = Resep buat ngetes 1 fitur.** Biar ngetesnya gak ngawur. 
 
### Komponen Wajib Test Case: 
1.  **Test Case ID**: TC-LOGIN-001 
3.  **Precondition**: User sudah terdaftar 
4.  **Steps**: 1. Buka halaman login. 2. Input email valid. 3. Input password valid. 4. Klik Login 
5.  **Expected Result**: User diarahkan ke halaman Dashboard 
6.  **Actual Result**: Dikosongkan dulu, diisi pas ngetes 
7.  **Status**: Pass / Fail 
 
## 2. Bug Report itu Apa? 
**Bug Report = Laporan polisi ke Developer.** Tujuan: Biar Dev bisa reproduksi bug tanpa nanya-nanya lagi. 
 
### Komponen Wajib Bug Report: 
1.  **Judul Bug**: [CRITICAL] Tombol Login tidak berfungsi saat password  karakter 
2.  **Severity**: Tinggi 
3.  **Priority**: Tinggi 
4.  **Environment**: Chrome 126, Windows 11, Staging 
5.  **Steps to Reproduce**: 1. Buka login. 2. Input email. 3. Input password 21 karakter. 4. Klik Login 
6.  **Expected Result**: Login berhasil 
7.  **Actual Result**: Tombol Login tidak bisa diklik 
8.  **Attachment**: Screenshot / Video screen record WAJIB 
