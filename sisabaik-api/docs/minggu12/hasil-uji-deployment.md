# Laporan Hasil Pengujian Deployment — Chapter 11

## 1. Informasi Deployment

- **Proyek:** SisaBaik Full Stack (Express + PostgreSQL + Vue 3)
- **Chapter:** 11 — Deployment Aplikasi Web
- **Branch:** `feature/deployment-sisabaik`
- **URL Produksi (Render):** `[ISI_URL_PRODUKSI_RENDER_DI_SINI]`
- **Database Cloud (Neon):** `[ISI_NAMA_HOST_NEON_TANPA_KREDENSIAL]`
- **Tanggal Pengujian:** `[ISI_TANGGAL_PENGUJIAN]`

## 2. Ringkasan Skrip Uji yang Tersedia

1. **Simulasi Produksi Lokal (`scripts/jalankan-lokal.js`):**
   ```bash
   cd sisabaik-api
   npm run build
   npm run start:local
   ```
2. **Uji Kontrak Deployment (`scripts/uji-deployment.js`):**
   ```bash
   # Uji lokal:
   node scripts/uji-deployment.js http://127.0.0.1:3000
   # Uji produksi:
   node scripts/uji-deployment.js https://nama-layanan-anda.onrender.com
   ```

## 3. Matriks Hasil Pengujian (`scripts/uji-deployment.js`)

| No. | Skenario Pemeriksaan | Hasil yang Diharapkan | Hasil Aktual (Lokal) | Hasil Aktual (Produksi) | Status |
|---|---|---|---|---|---|
| 1 | `GET /healthz` | `200 OK`, JSON `{ success: true, data: { status: "ok" } }` | [Belum diisi] | [Belum diisi] | [Menunggu Eksekusi] |
| 2 | `GET /api/health` | `200 OK`, `database: "connected"` | [Belum diisi] | [Belum diisi] | [Menunggu Eksekusi] |
| 3 | `GET /` (HTML Vue) | `200 OK`, `text/html`, memuat `#app` | [Belum diisi] | [Belum diisi] | [Menunggu Eksekusi] |
| 4 | Aset `/assets/*.js` & `/assets/*.css` | `200 OK` dengan Content-Type sesuai | [Belum diisi] | [Belum diisi] | [Menunggu Eksekusi] |
| 5 | `GET /api/tidak-ada` | `404 Not Found` (`success: false`) | [Belum diisi] | [Belum diisi] | [Menunggu Eksekusi] |
| 6 | `GET /api/auth/saya`, `/api/dashboard`, `/api/pesanan` tanpa token | `401 Unauthorized` (`success: false`) | [Belum diisi] | [Belum diisi] | [Menunggu Eksekusi] |
| 7 | `GET /.env` dan `GET /server.js` | `404 Not Found` (file sensitif tidak terekspos) | [Belum diisi] | [Belum diisi] | [Menunggu Eksekusi] |

## 4. Bukti Output Terminal & Tangkapan Layar

### Output `node scripts/uji-deployment.js`
```text
[Tempelkan output terminal `node scripts/uji-deployment.js <URL_PRODUKSI>` di sini]
```

### Bukti Tangkapan Layar Produksi
- `[TAMBAHKAN_LINK_ATAU_GAMBAR_SCREENSHOT_RENDER_HEALTH_DAN_UI_LIVE_DI_SINI]`
