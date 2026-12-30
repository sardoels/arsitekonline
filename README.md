# Jasa Arsitek Jabar (`jasaarsitekjabar.biz.id`)

Paket situs statis siap deploy ke **Cloudflare Pages** (via GitHub auto-deploy atau Upload Direct).

## Isi Paket
- `index.html` — Halaman utama + kalkulator estimator Bangun Baru & Renovasi + verifikasi lahan Luxury + Open Graph WhatsApp + JSON-LD schema
- `images/hero.jpg`, `images/standar.jpg`, `images/cluster.jpg`, `images/luxury.jpg` — Aset gambar teroptimasi
- `images/og-cover.jpg` — Thumbnail pratinjau link WhatsApp/Facebook/Telegram (1200×630 px)
- `robots.txt` — Instruksi crawler mesin pencari
- `sitemap.xml` — Peta situs untuk Google Search Console
- `llms.txt` — Ringkasan terstruktur untuk AI Search
- `_headers` — Header keamanan dan aturan cache Cloudflare Pages

## Cara Deploy ke Cloudflare Pages
1. Ekstrak seluruh isi ZIP ini ke repository GitHub (atau upload langsung lewat **Workers & Pages → + Create application → Pages → Upload assets**).
2. Hubungkan custom domain `jasaarsitekjabar.biz.id` pada tab **Custom domains**.
3. Daftarkan `https://jasaarsitekjabar.biz.id/sitemap.xml` ke **Google Search Console**.
4. Saat pertama kali share ke WhatsApp, tes tambahkan `?v=2` bila cache pratinjau masih kosong.
