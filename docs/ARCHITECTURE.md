# Arsitektur - PinjamLab

## Teknologi
- Frontend: HTML, CSS
- Backend: PHP native
- Database: MySQL

## Alur
Browser -> PHP -> MySQL

## Rencana Struktur Folder
- /config - koneksi database
- /auth - login dan logout
- /alat - CRUD alat
- /peminjaman - pinjam, kembali, riwayat
- /assets - CSS dan gambar

## Tabel Database
- users: id, username, password
- alat: id, nama, stok
- peminjaman: id, alat_id, nama_peminjam, jumlah, tgl_pinjam, tgl_kembali, status

## Keamanan
- Password di-hash, query memakai prepared statement, halaman admin dicek session.
