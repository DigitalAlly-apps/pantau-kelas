# Pantau Kelas

Aplikasi web & PWA untuk membantu guru mengelola aktivitas kelas sehari-hari—mulai dari absensi harian dan ujian, catatan perkembangan siswa, pembinaan kasus, jadwal mengajar, hingga rekap dan ekspor laporan.

## Fitur Utama

- **Absensi Harian & Ujian** (`AbsenPage`, `RekapUjianPage`): pencatatan kehadiran (`H`, `S`, `I`, `A`), konfirmasi tanggal, serta rekap sesi ujian (`UTS`, `UAS`, `Harian`).
- **Manajemen Kelas & Siswa** (`SiswaPage`): pengelolaan daftar kelas (`SD`, `SMP`, `SMA`), data siswa (`NIS`), serta impor/ekspor data.
- **Catatan & Kasus Siswa** (`CatatanPage`, `KasusPage`): pencatatan prestasi, perkembangan, ibadah, serta tindak lanjut kasus pembinaan.
- **Jurnal & Jadwal Mengajar** (`JurnalPage`, `HomePage`): jadwal pelajaran mingguan, tanggal libur, dan ringkasan aktivitas harian.
- **Laporan & Riwayat** (`LaporanPage`, `RiwayatPage`, `LaporanRiwayatPage`): filter riwayat dan ekspor laporan ke format Excel/dokumen.
- **PWA & Pengingat** (`src/sw.ts`, `supabase/functions/send-push-reminders`): dukungan offline-first dengan sinkronisasi Supabase dan Web Push Notification.

## Arsitektur & Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix UI), Lucide Icons, Recharts.
- **PWA**: `vite-plugin-pwa` (custom service worker `src/sw.ts`).
- **Backend & Database**: Supabase (Auth, PostgreSQL dengan Row Level Security per akun, dan Edge Functions).
- **Testing**: Vitest (`npm run test`) dan Playwright.
- **Package Manager**: `npm` (`package-lock.json`).

## Struktur Direktori

```text
src/
  pages/                 # Halaman utama aplikasi
  components/            # Komponen UI & widget
  lib/                   # Utilitas, sinkronisasi, dan ekspor
  sw.ts                  # Service worker PWA & push handler
supabase/
  migrations/            # Skema database & RLS policies terurut
  functions/             # Edge Functions (send-push-reminders)
  config.toml            # Konfigurasi proyek Supabase
```

## Setup Lokal

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Konfigurasi environment**

   Salin `.env.example` menjadi `.env.local` dan isi kredensial Supabase serta VAPID public key:

   ```bash
   cp .env.example .env.local
   ```

   Variabel yang dibutuhkan:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_PUSH_VAPID_PUBLIC_KEY` (opsional, untuk Web Push; lihat `supabase/WEB_PUSH_SETUP.md`)

3. **Database Supabase**

   Jalankan migration di `supabase/migrations/` secara berurutan melalui Supabase CLI (`supabase db push`) atau SQL Editor:
   1. `20260803000000_initial_schema.sql`
   2. `20260815000000_security_hardening.sql`
   3. `20260825054258_web_push_subscriptions.sql`
   4. `20260825122933_deleted_kelas_tombstones.sql`

4. **Jalankan server development**

   ```bash
   npm run dev
   ```

## Script Tersedia

- `npm run dev` — Menjalankan server development Vite.
- `npm run build` — Build produksi + service worker PWA ke `dist/`.
- `npm run test` — Menjalankan unit test dengan Vitest.
- `npm run lint` — Menjalankan ESLint.
