# Dokumentasi Deployment & Minggu 12 — Chapter 11

Folder ini berisi daftar periksa persiapan deployment cloud (Render + PostgreSQL cloud / Neon) serta template laporan hasil pengujian deployment untuk aplikasi **SisaBaik**.

## 1. Daftar Periksa Persiapan Deployment

### A. Build Frontend & Kesiapan Aplikasi
- [ ] Jalankan build frontend produksi dari folder `sisabaik-api`:
  ```bash
  npm run build
  ```
- [ ] Pastikan hasil build berada di `sisabaik-api/frontend/dist/` dan tidak ikut terkomit ke Git (tercover oleh `.gitignore`).
- [ ] Pastikan Node.js versi `>=22` sesuai `engines` di `sisabaik-api/package.json`.

### B. Skema & Inisialisasi Database Cloud (Neon / PostgreSQL)
- [ ] Siapkan database PostgreSQL cloud (mis. Neon) dengan koneksi SSL aktif (`sslmode=require`).
- [ ] Terapkan skema cloud `database/11_schema_cloud.sql` dan migrasi aplikasi (`database/12_alur_transaksi.sql` melalui skrip inisialisasi):
  ```bash
  npm run db:init:cloud
  # atau migrasi:
  npm run db:migrate:cloud
  ```
- [ ] Jika memerlukan data demo cloud & verifikasi penyedia cloud:
  ```bash
  npm run demo:cloud:init
  npm run penyedia:verifikasi:cloud
  ```

### C. Variabel Environment Produksi (`.env.cloud`)
Gunakan `sisabaik-api/.env.cloud.example` sebagai acuan pengisian Environment Variables di dashboard Render (jangan pernah mengkomit `.env.cloud` asli ke Git):
- `NODE_ENV=production`
- `PORT=3000` (atau sesuai port yang disediakan platform)
- `DATABASE_URL` (connection string PostgreSQL cloud dengan `?sslmode=require`)
- `PGSSLMODE=require`
- `JWT_SECRET` (secret acak 64 digit hex / minimal 32 karakter)
- `JWT_EXPIRES_IN=1d`
- `CORS_ORIGIN` (URL layanan produksi Render, mis. `https://nama-layanan-anda.onrender.com`)

### D. Verifikasi Pasca-Deploy (Untuk Diisi Setelah Deploy)
- [ ] **URL Produksi Render:** `[ISI_URL_PRODUKSI_RENDER_DI_SINI]`
- [ ] **Tangkapan Layar Dashboard / Aplikasi Live:** `[TAMBAHKAN_SCREENSHOT_PRODUKSI_DI_SINI]`
- [ ] Jalankan verifikasi endpoint produksi:
  ```bash
  node scripts/uji-deployment.js https://nama-layanan-anda.onrender.com
  ```

## 2. Daftar Dokumen di Folder Ini

- [hasil-uji-deployment.md](./hasil-uji-deployment.md) — Laporan pengujian deployment lokal dan produksi (`scripts/uji-deployment.js` & `scripts/jalankan-lokal.js`).
