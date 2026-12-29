# Laporan Hasil Pengujian Autentikasi & RBAC — Chapter 8

## 1. Informasi Pengujian

- **Proyek:** SisaBaik REST API
- **Chapter:** 8 — Autentikasi, Otorisasi (RBAC), dan Kepemilikan Resource
- **Branch:** `feature/auth-rbac`
- **Database target:** `sisabaik_dev` (saat menjalankan `scripts/uji-auth.js`)
- **Base URL:** `http://127.0.0.1:3000`
- **Skrip acuan:** `scripts/uji-auth.js`, `scripts/verifikasi-penyedia.js`, `src/middleware/batas-auth.js`
- **Status eksekusi saat dokumen dibuat:** PostgreSQL lokal tidak aktif (`127.0.0.1:5432` tidak merespons), sehingga hasil aktual ditandai sebagai template untuk diisi setelah pengujian dijalankan di lingkungan lokal.

## 2. Tujuan Pengujian

Memastikan mekanisme registrasi pembeli dan penyedia, hashing kata sandi dengan `bcryptjs`, autentikasi JWT, verifikasi penyedia, pembatasan akses berbasis peran (RBAC), isolasi kepemilikan resource (`penawaran` dan `pesanan`), invalidasi sesi saat logout, serta pembatasan laju permintaan (`express-rate-limit`) berjalan sesuai spesifikasi Chapter 8.

## 3. Matriks Skenario Pengujian

| No. | Kategori | Skenario Pengujian | Hasil yang Diharapkan | Hasil Aktual | Status |
|---|---|---|---|---|---|
| 1 | Autentikasi | Akses `GET /api/pesanan` tanpa token | API mengembalikan `401 Unauthorized` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 2 | Autentikasi | Akses `GET /api/auth/saya` dengan token tidak valid | API mengembalikan `401 Unauthorized` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 3 | Registrasi Penyedia | `POST /api/auth/registrasi-penyedia` valid | Status `201`, peran `penyedia`, `statusVerifikasi: "menunggu"`, sandi tersimpan sebagai hash bcrypt | [Belum dijalankan] | [Menunggu Eksekusi] |
| 4 | Verifikasi Penyedia | Penyedia belum terverifikasi akses `GET /api/penawaran/milik-saya` | Status `403`, kode error `PROVIDER_NOT_VERIFIED` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 5 | Verifikasi Penyedia | Jalankan `verifikasiPenyedia` lalu cek `GET /api/auth/saya` | Status `200`, `statusVerifikasi: "terverifikasi"` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 6 | Registrasi Pembeli | `POST /api/auth/registrasi` valid | Status `201`, peran otomatis `pembeli`, `kata_sandi_hash` tidak dikembalikan | [Belum dijalankan] | [Menunggu Eksekusi] |
| 7 | Registrasi Pembeli | `POST /api/auth/registrasi` memaksa `peran: "penyedia"` atau email duplikat | `400` untuk peran ilegal; `409` untuk email duplikat | [Belum dijalankan] | [Menunggu Eksekusi] |
| 8 | Login | `POST /api/auth/login` dengan sandi salah vs email tidak terdaftar | Keduanya mengembalikan `401` dengan payload error identik (anti-enumerasi) | [Belum dijalankan] | [Menunggu Eksekusi] |
| 9 | RBAC | Pembeli mencoba `POST /api/penawaran` | Status `403 Forbidden` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 10 | RBAC & Validasi | Penyedia mengirim `penyediaId` milik penyedia lain pada `POST /api/penawaran` | Status `400 Bad Request` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 11 | RBAC | Penyedia terverifikasi mencoba `POST /api/pesanan` | Status `403 Forbidden` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 12 | Kepemilikan | Penyedia B mencoba `PUT` atau `DELETE` penawaran milik Penyedia A | Status `404 Not Found` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 13 | Kepemilikan | Pembeli lain / Penyedia lain mengakses `GET /api/pesanan/:id` yang bukan miliknya | Status `404 Not Found` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 14 | Kepemilikan | Pemilik penawaran mengakses `GET /api/pesanan/:id` dan `GET /api/penawaran/milik-saya` | Status `200`, hanya menampilkan data terkait miliknya | [Belum dijalankan] | [Menunggu Eksekusi] |
| 15 | Integritas & Snapshot | Pembeli melihat `GET /api/pesanan/:id` setelah harga penawaran diubah; penyedia menghapus penawaran berpesanan | `hargaSatuan` tetap snapshot lama; `DELETE` mengembalikan `409 Conflict` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 16 | Draft & Logout | Penawaran `draft` tidak tampil di endpoint publik (`404`); `POST /api/auth/logout` menginvalidasi seluruh sesi aktif | `204` saat logout; token lama & sesi kedua mengembalikan `401` pada `GET /api/auth/saya` | [Belum dijalankan] | [Menunggu Eksekusi] |
| 17 | Rate Limit | Percobaan gagal berulang pada `/api/auth/login` (>20x/15 menit) dan `/api/auth/registrasi*` (>50x/15 menit) | Status `429`, kode `AUTH_RATE_LIMIT` / `REGISTRATION_RATE_LIMIT`, header `Retry-After` | [Belum dijalankan] | [Menunggu Eksekusi] |

## 4. Perintah Eksekusi Pengujian Otomatis

Setelah PostgreSQL lokal aktif, skema `database/07_auth.sql` diterapkan, dan `.env` dikonfigurasi (termasuk `JWT_SECRET` 64 digit hex):

```bash
cd sisabaik-api
npm start
# Di terminal lain:
node scripts/uji-auth.js
```

Tempelkan output terminal aktual di bawah ini setelah pengujian dijalankan:

```text
[Belum dijalankan — tempelkan output `node scripts/uji-auth.js` di sini setelah PostgreSQL lokal aktif]
```
