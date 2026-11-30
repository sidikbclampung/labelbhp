# Label BHP — Pintu Masuk (GitHub Pages)

Repositori ini hanya berisi halaman pintu masuk. Aplikasi, database (Google Sheets), dan foto (Drive)
tetap berjalan di Google Apps Script. Alamat GitHub Pages akan membuka aplikasi.

## Pasang
1. Buat repositori baru di GitHub (publik, mis. `label-bhp`) dan unggah 4 berkas: `index.html`, `config.js`, `404.html`, `README.md`.
2. Edit `config.js`: ganti `EXEC_URL` dengan URL Web App (berakhiran `/exec`).
3. Repositori → **Settings → Pages** → *Build and deployment*: Source **Deploy from a branch**, Branch **main**, folder **/ (root)** → **Save**.
4. Tunggu 1–2 menit. Alamat: `https://NAMA-GITHUB.github.io/label-bhp/`.
5. (Opsional) domain sendiri: Settings → Pages → *Custom domain*.

## Catatan
- Jangan mengubah URL `/exec` pada deployment Apps Script; QR label memakainya. Pembaruan kode: Kelola deployment → Versi baru.
- `MODE: 'redirect'` (bawaan) membuka aplikasi penuh layar. Gunakan `'iframe'` hanya bila alamat GitHub harus tetap tampil
  (cetak/PDF/kamera dapat terbatas di dalam bingkai).
- Jangan menaruh password, token, atau ID spreadsheet di repositori ini. Hanya URL `/exec` yang ada di `config.js`.
