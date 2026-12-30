# KitabAudio (`kitabaudio.web.app`)

Situs rangkuman **review perangkat audio terbaru** bergaya ringkas, padat, dan ringan di HP (*WebP* terkompresi, *system font*, pipeline **Pola 1** otomatis ke Firebase Hosting, dilengkapi **Admin Dashboard** & **Auto-Publisher YouTube Fernanda Gunsan tiap 1 jam**).

> **Catatan independen:** KitabAudio bukan situs resmi channel YouTube Fernanda Gunsan. Seluruh artikel diringkas ulang secara orisinal dengan mencantumkan tautan referensi video publiknya.

## Perintah Utama
```bash
npm run sync                   # Sinkronisasi data/articles.csv + Firestore + Shopee
npm run auto-article -- --dry-run --count=10  # Uji pemilihan hingga 10 video review berikutnya dari YouTube Fernanda Gunsan
npm run build                  # Bangun halaman statis (termasuk /dashboard & /review-view)
npm run verify                 # Verifikasi HTML, budget mobile, SEO, & kepatuhan afiliasi
npm run deploy                 # Build, verify, & deploy ke kitabaudio.web.app
```

## Auto-Publisher YouTube Tiap 1 Jam
Workflow `.github/workflows/hourly-fernandagunsan.yml` berjalan secara terjadwal untuk:
1. Mengecek video baru (RSS) dan mengindeks antrean channel `@fernandagunsanchannel` (`UCsoj8-GwgoYDAV59f9HEDnQ`) ke `data/channel-queue.json`.
2. Mengunduh thumbnail WebP terkompresi dan menyusun ringkasan review audio orisinal.
3. Melakukan `sync` (termasuk edit/artikel manual dari Dashboard Firestore), `build`, `verify`, commit `[skip ci]`, dan deploy ke `https://kitabaudio.web.app`.

## Setup Secrets GitHub Actions
Tambahkan secret berikut di **Settings → Secrets and variables → Actions** repo `alharo/kitabaudio`:
- `FIREBASE_TOKEN` (wajib untuk auto-deploy ke Firebase Hosting `kitabaudio`)
- `GEMINI_API_KEY` / `GROQ_API_KEY` / `OPENROUTER_API_KEY` (opsional untuk ringkasan AI)
- `SHOPEE_AFFILIATE_ID`, `SHOPEE_APP_ID`, `SHOPEE_APP_SECRET`, `GOOGLE_SHEET_CSV_URL` (opsional)
