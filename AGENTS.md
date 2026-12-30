# AGENTS.md - PinjamLab

## Tentang Project
PinjamLab adalah web sederhana untuk mencatat peminjaman dan pengembalian alat lab.

## Status
Tahap dokumentasi. Belum ada kode aplikasi.

## Baca Dulu
1. docs/PRD.md - kebutuhan dan fitur
2. docs/ARCHITECTURE.md - teknologi dan struktur
3. docs/PLAN.md - urutan pengerjaan
4. docs/PROGRESS.md - kondisi terakhir

## Teknologi
- PHP native, MySQL, HTML, CSS

## Aturan Kerja
- Kerjakan satu fitur dalam satu waktu sesuai PLAN.md.
- Jangan menambah fitur di luar PRD.md tanpa persetujuan.
- Gunakan prepared statement untuk semua query.
- Simpan password dengan password_hash().
- Jangan commit password atau file konfigurasi rahasia.
- Perbarui PROGRESS.md setiap selesai satu tugas.

## Gaya Kode
- Nama variabel dan file jelas dan konsisten (snake_case).
- Pisahkan koneksi database ke satu file.

## Commit
Gunakan pesan singkat, contoh: `docs: tambah PRD` atau `feat: login admin`.
