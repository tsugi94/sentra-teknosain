[README.md](https://github.com/user-attachments/files/36953195/README.md)
# Server Sentra v1.2
1. Unggah folder ini ke repositori GitHub privat.
2. Render: buat PostgreSQL (paket berbayar agar data permanen), lalu Web Service Node. Build: npm install, Start: npm start.
3. Environment: DATABASE_URL (Internal Database URL), ADMIN_EMAIL, ADMIN_PASSWORD (min. 8, akun penjual),
   MIDTRANS_SERVER_KEY (sandbox), BITESHIP_API_KEY, ORIGIN_POSTAL (kode pos pengiriman Anda).
4. Midtrans > Payment Notification URL: https://ALAMAT-ANDA/midtrans/notify
5. Aplikasi: Menu > Keluar akun, isi alamat server, masuk dengan akun penjual, lalu Menu > Kelola produk.
