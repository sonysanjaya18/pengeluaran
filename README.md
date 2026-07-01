# Buku Kas — Panduan Upload ke GitHub & Install di HP

## Isi folder ini
- `index.html` — aplikasinya
- `manifest.json` — biar bisa di-install jadi app
- `service-worker.js` — biar bisa jalan offline
- `icon-192.png`, `icon-512.png` — icon app

## Langkah 1: Buat akun & repository GitHub
1. Buka [github.com](https://github.com), daftar kalau belum punya akun (gratis).
2. Klik tombol **"New"** (atau `+` di kanan atas → **New repository**).
3. Isi nama repo, misal `buku-kas`. Pilih **Public**. Klik **Create repository**.

## Langkah 2: Upload file
1. Di halaman repo yang baru dibuat, klik **"uploading an existing file"** (atau menu **Add file → Upload files**).
2. Drag & drop **semua isi folder ini** (`index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`) — jangan upload folder-nya, upload isinya langsung ke root repo.
3. Scroll ke bawah, klik **Commit changes**.

## Langkah 3: Aktifkan GitHub Pages
1. Di repo, buka tab **Settings**.
2. Di sidebar kiri, klik **Pages**.
3. Di bagian **Build and deployment → Source**, pilih **Deploy from a branch**.
4. Di **Branch**, pilih `main` dan folder `/ (root)`. Klik **Save**.
5. Tunggu 1-2 menit, refresh halaman itu. Nanti muncul link kayak:
   `https://username-kamu.github.io/buku-kas/`

## Langkah 4: Install di HP

**Android (Chrome):**
1. Buka link di atas pakai Chrome.
2. Ketuk menu titik tiga (⋮) di pojok kanan atas.
3. Pilih **"Install app"** atau **"Add to Home screen"**.
4. Icon app-nya muncul di homescreen, buka kayak app biasa (fullscreen, tanpa address bar).

**iPhone (Safari):**
1. Buka link di atas pakai Safari (harus Safari, bukan Chrome).
2. Ketuk tombol **Share** (kotak dengan panah ke atas) di bawah.
3. Scroll, pilih **"Add to Home Screen"**.
4. Icon app-nya muncul di homescreen.

## Catatan penting
- **Data tersimpan per-HP.** Kalau istrimu install dari HP dia sendiri, catatannya bakal terpisah dari punyamu (belum sinkron/shared). Ini bisa ditambahin nanti kalau perlu.
- **Update app:** Setiap kali aku kasih file baru, cukup upload ulang `index.html` (timpa yang lama) ke repo GitHub yang sama lewat **Add file → Upload files**, lalu commit. Perubahan otomatis muncul di link yang sama dalam 1-2 menit (kadang perlu tutup-buka app lagi di HP, atau hapus dari homescreen & add lagi kalau nggak ke-update).
- **Mic (voice note)** paling stabil di Chrome Android. Di iPhone/Safari kadang terbatas — kalau nggak jalan, pakai jalur ketik teks aja, hasilnya sama.
