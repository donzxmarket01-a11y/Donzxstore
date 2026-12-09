# DONZX STORE Website

Website starter responsif dengan tema hitam-merah. Berisi:
- Home, katalog Joki dan Digital
- Form pemesanan dan nomor antrian
- Pencarian pesanan pelanggan berdasarkan nomor WhatsApp
- Admin panel demo untuk mengubah status dan export CSV

## Jalankan
Buka `index.html` di browser.

## Publikasikan ke Vercel
1. Buat akun di https://vercel.com/
2. Buat repository GitHub dan unggah `index.html` (atau unggah folder project).
3. Di Vercel pilih **Add New → Project**, impor repository tersebut.
4. Framework preset pilih **Other**, Build Command kosong, Output Directory `.`.
5. Klik **Deploy**.

## Penting sebelum operasional
Versi ini adalah prototype frontend. Data pesanan disimpan di localStorage browser, sehingga hanya terlihat di perangkat/browser yang sama. Login admin demo (`admin` / `donzx123`) bukan autentikasi aman dan tidak boleh dipakai untuk data pelanggan sungguhan. Agar pesanan lintas perangkat tersinkron dan admin aman, perlu backend/database (misalnya Supabase), autentikasi server-side, aturan akses, serta konfigurasi rahasia di environment variables. Ganti katalog dan harga contoh sesuai layanan resmi DONZX STORE.
