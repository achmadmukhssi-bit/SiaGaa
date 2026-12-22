# SIAGA — Sistem Informasi Area dan Garda Ajinomoto

Aplikasi web dashboard sistem informasi area pabrik, peta navigasi, layanan darurat (hotline emergency call), informasi keselamatan, serta pelaporan temuan bahaya real-time.

## Struktur Folder
- `index.html` — Halaman utama aplikasi (Login, Dashboard Pekerja/Guest, & Monitoring HSE)
- `vercel.json` — Konfigurasi deployment untuk Vercel
- `.gitignore` — Daftar file/folder yang diabaikan Git

## Cara Deploy ke GitHub & Vercel
1. Buat repository baru di **GitHub** (misalnya `siaga-ajinomoto`).
2. Ekstrak seluruh isi file ZIP ini dan unggah (`index.html`, `vercel.json`, `README.md`, `.gitignore`) ke repository GitHub tersebut.
3. Buka [Vercel](https://vercel.com), klik **Add New Project**, lalu pilih repository GitHub Anda.
4. Klik **Deploy** (tidak perlu pengaturan build command karena menggunakan static HTML).
