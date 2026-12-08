<!-- portfolio
title_id: JoyVer — Katalog Jasa Kreatif & Pelacakan Pesanan
title_en: JoyVer — Creative Services Catalog & Order Tracking
summary_id: Website katalog jasa kreatif (undangan digital, website usaha, dan buket bunga) dengan alur pemesanan otomatis ke WhatsApp, pelacakan progres pesanan tanpa login, notifikasi email Resend, serta dashboard admin berbasis Supabase.
summary_en: A creative services catalog website (digital invitations, business websites, and flower bouquets) featuring automated WhatsApp ordering, login-free order progress tracking, Resend email notifications, and a Supabase-powered admin dashboard.
category: web
year: 2026
role_id: Fullstack Developer
role_en: Fullstack Developer
tech_stack: Next.js, React, TypeScript, Tailwind CSS, Supabase, PostgreSQL, Resend, Vercel
background_id: Penyedia jasa kreatif skala kecil sering kesulitan mengelola katalog layanan, pencatatan order dari WhatsApp, serta komunikasi progres pengerjaan kepada pelanggan secara rapi tanpa sistem yang rumit atau biaya operasional tinggi.
background_en: Small creative service providers often struggle to manage service catalogs, track WhatsApp orders, and communicate work progress clearly to customers without complex systems or high operational costs.
solution_id: Membangun katalog jasa kreatif yang dinamis dengan harga mulai-dari dan formulir order otomatis terhubung ke WhatsApp admin | Menyediakan fitur pelacakan progres pesanan publik menggunakan kode order (JV-xxxx) dan nomor WhatsApp tanpa perlu akun pelanggan | Mengembangkan dashboard admin lengkap dengan Row Level Security (RLS) Supabase untuk manajemen order, penugasan tim, unggah bukti progres, moderasi testimoni, dan notifikasi email via Resend
solution_en: Built a dynamic creative services catalog with starting prices and an order form that automatically redirects to admin WhatsApp | Implemented public order progress tracking using order code (JV-xxxx) and WhatsApp number without requiring customer accounts | Developed a full admin dashboard backed by Supabase Row Level Security (RLS) for order management, team assignment, progress proof uploads, testimonial moderation, and Resend email notifications
result_id: Menghasilkan platform katalog dan manajemen pesanan yang ringan, mobile-first, dan siap produksi untuk mempercepat proses konversi order via WhatsApp sekaligus meningkatkan transparansi progres pengerjaan kepada pelanggan.
result_en: Delivered a lightweight, mobile-first, production-ready catalog and order management platform that streamlines WhatsApp order conversion while improving work progress transparency for customers.
-->

# 🍀 JoyVer

> **We Create Joy.**  
> Website katalog jasa kreatif (undangan digital, website usaha, buket bunga, dan lainnya) dengan alur pemesanan otomatis ke WhatsApp serta pelacakan progres pesanan secara transparan.

![Next.js](https://img.shields.io/badge/Next.js-15-black?style=flat-square&logo=next.js)
![React](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth_%26_DB-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-Email-000000?style=flat-square)

Acuan lengkap desain dan spesifikasi proyek tersedia di [`PROJECT_BRIEF.md`](./PROJECT_BRIEF.md).

---

## ✨ Fitur Utama

### 🌐 Halaman Publik
- **Katalog Layanan Dinamis** — Menampilkan kategori jasa, deskripsi, foto karya, dan harga *"mulai dari"* yang dapat dikelola penuh oleh admin.
- **Form Order + Redirect WhatsApp** — Pesanan tersimpan otomatis dengan kode unik (`JV-xxxx`), lalu pelanggan langsung diarahkan ke WhatsApp admin dengan pesan terisi otomatis.
- **Lacak Pesanan (`/lacak`)** — Pelanggan cukup memasukkan **kode order + nomor WhatsApp** untuk memantau status pesanan, catatan, dan bukti foto progres tanpa perlu membuat akun.
- **Halaman Tim & Testimoni** — Menampilkan profil tim beserta tag keahlian, serta ulasan pelanggan yang telah dimoderasi admin.
- **SEO & Legal** — Dilengkapi halaman Tentang, Syarat & Ketentuan, Kebijakan Privasi, canonical metadata, `robots.ts`, `sitemap.ts`, dan OpenGraph image.

### 🛠️ Dashboard Admin (`/adalahpokoknya`)
- **Manajemen Order** — Ubah status (`Menunggu konfirmasi`, `Deal`, `Dikerjakan`, `Selesai`, `Dibatalkan`), set harga final, tugaskan anggota tim, dan unggah catatan/foto progres.
- **CRUD Katalog & Tim** — Kelola kategori, layanan, harga, dan profil anggota tim tanpa mengubah kode.
- **Moderasi Testimoni** — Setujui atau sembunyikan testimoni pelanggan sebelum tampil di halaman publik.
- **Notifikasi Email Otomatis (Resend)** — Mengirim ringkasan order baru beserta tautan langsung ke detail order admin secara *best-effort* tanpa menghambat redirect WhatsApp pelanggan.
- **Keamanan RLS** — Dilindungi Supabase Row Level Security (RLS) dan rate limiting pada form publik.

---

## 🔄 Alur Pemesanan

```mermaid
flowchart LR
    A[Lihat Katalog] --> B[Isi Form Order]
    B --> C[Kode JV-xxxx Dibuat]
    C --> D[Redirect ke WhatsApp Admin]
    D --> E[Deal & Penugasan Tim]
    E --> F[Pelanggan Lacak Progres]
    F --> G[Selesai & Testimoni]
```

---

## 🧱 Tech Stack

| Lapisan | Teknologi |
|---|---|
| Framework | Next.js 15 (App Router) & React 19 |
| Bahasa | TypeScript 5.7 |
| Styling | Tailwind CSS 4 |
| Database, Auth & Storage | Supabase (PostgreSQL + RLS) |
| Email Notifikasi | Resend |
| Deployment | Vercel |

---

## 🚀 Menjalankan Secara Lokal

```bash
npm install
cp .env.example .env.local   # Isi kunci Supabase, URL situs, dan Resend (opsional lokal)
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser.

---

## 🗄️ Menyiapkan Supabase

1. Buat proyek baru di [supabase.com](https://supabase.com).
2. Jalankan [`supabase/migrations/0001_init.sql`](./supabase/migrations/0001_init.sql) di SQL Editor.
3. Jalankan [`supabase/migrations/0002_admin_notification_email.sql`](./supabase/migrations/0002_admin_notification_email.sql) untuk menambah pengaturan email penerima admin. *(Jika `0001_init.sql` sudah pernah dijalankan, cukup jalankan `0002`).*
4. *(Opsional)* Jalankan [`supabase/seed.sql`](./supabase/seed.sql) untuk mengisi data contoh.
5. Buat user admin di menu **Authentication**, lalu daftarkan UUID-nya ke tabel `admins` (contoh query ada di bagian bawah `seed.sql`).
6. Salin `NEXT_PUBLIC_SUPABASE_URL` dan `NEXT_PUBLIC_SUPABASE_ANON_KEY` ke `.env.local`.

---

## 📧 Notifikasi Email Order Baru (Resend)

Notifikasi email berjalan secara *best-effort* setelah response dikirim agar pelanggan tetap langsung diarahkan ke WhatsApp. Jika API key kosong atau pengiriman gagal, order tetap tersimpan normal dan error hanya dicatat di log server.

1. Buat akun di [Resend](https://resend.com) dan verifikasi domain pengirim.
2. Buat API key, lalu isi variabel berikut di `.env.local` dan Vercel:
   - `RESEND_API_KEY` — API key dari Resend.
   - `RESEND_FROM_EMAIL` — Alamat pengirim pada domain terverifikasi (misal: `JoyVer <notifikasi@domain-anda.id>`).
   - `ADMIN_NOTIFICATION_EMAIL` — Alamat email admin penerima notifikasi.
   - `NEXT_PUBLIC_SITE_URL` — URL website publik tanpa slash di akhir.
3. Penerima utama dapat diatur lewat dashboard `/adalahpokoknya/pengaturan` pada field **Email Notifikasi Admin** (fallback ke `ADMIN_NOTIFICATION_EMAIL` jika kosong).

---

## 📁 Struktur Proyek

```text
src/
├── app/
│   ├── (site)/          # Halaman publik (Beranda, Layanan, Tim, Lacak, Legal)
│   ├── adalahpokoknya/  # Dashboard admin & autentikasi
│   ├── robots.ts        # Konfigurasi robots.txt
│   └── sitemap.ts       # Sitemap dinamis
└── lib/
    ├── site.ts          # Konfigurasi situs, label status, helper WhatsApp/Rupiah
    ├── email.ts         # Notifikasi order baru via Resend (best-effort)
    └── supabase/        # Klien Supabase (browser & server)
supabase/
├── migrations/          # Skema database PostgreSQL + RLS
└── seed.sql             # Data contoh awal
```

---

## 📜 Perintah Tersedia

| Perintah | Fungsi |
|---|---|
| `npm run dev` | Menjalankan server pengembangan |
| `npm run build` | Build aplikasi untuk produksi |
| `npm run start` | Menjalankan hasil build produksi |
| `npm run lint` | Pemeriksaan ESLint |
| `npm run typecheck` | Pengecekan tipe TypeScript (`tsc --noEmit`) |
