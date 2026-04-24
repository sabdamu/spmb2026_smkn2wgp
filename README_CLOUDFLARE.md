# Panduan Deploy SMK Negeri 2 Waingapu ke Cloudflare Pages

Ikuti langkah-langkah berikut untuk meng-online-kan aplikasi pendaftaran ini menggunakan Cloudflare Pages:

## Persiapan
1. Pastikan Anda sudah memiliki akun [Cloudflare](https://dash.cloudflare.com/).
2. Push kode ini ke repository Git (GitHub atau GitLab).

## 🚨 Solusi Jika Layar Putih (White Screen)
Jika Anda melihat layar putih setelah deploy, itu tandanya Anda mengunggah **kode sumber** (bahan mentah) bukan **hasil build** (masakan jadi).

### Opsi 1: Menggunakan Git (Sangat Direkomendasikan)
1. Hubungkan repository GitHub Anda ke Cloudflare Pages.
2. Pada tab **Build settings**, pastikan konfigurasinya seperti ini:
   - **Framework preset**: `Vite`
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
3. Klik **Save and Deploy**. Cloudflare akan mengurus sisanya.

### Opsi 2: Upload Manual (Direct Upload)
Jika Anda mengunggah file secara manual dengan cara "drag & drop":
1. Anda **TIDAK BOLEH** langsung mengunggah file dari folder ini.
2. Anda harus menjalankan `npm run build` di terminal komputer Anda terlebih dahulu.
3. Setelah selesai, akan muncul folder baru bernama `dist`.
4. Unggah **ISI dalam folder `dist`** tersebut ke Cloudflare, **BUKAN** folder utamanya.

## Pengaturan Tambahan
Aplikasi ini sudah dilengkapi dengan file `public/_redirects` agar navigasi SPA berjalan lancar di Cloudflare.

Jika Anda memiliki environment variables (seperti API Keys), tambahkan di menu **Settings** -> **Functions** -> **Environment variables** di dashboard Pages Anda.
