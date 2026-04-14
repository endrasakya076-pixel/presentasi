# Presentasi

Repository ini berisi contoh presentasi menggunakan Reveal.js (Markdown).

Apa yang saya tambahkan:

- docs/index.html — file HTML yang memuat Reveal.js dari CDN dan menampilkan slides dari docs/slides.md
- docs/slides.md — contoh slide dalam format Markdown
- .nojekyll — file kosong agar GitHub Pages tidak mengaktifkan Jekyll
- LICENSE — lisensi MIT dengan pemilik endrasakya076-pixel

Cara menampilkan presentasi:

1. Menggunakan GitHub Pages (direkomendasikan):
   - Buka Settings -> Pages di repository GitHub.
   - Pilih sumber (Source) "Branch: main" dan folder "/docs" lalu simpan.
   - Setelah beberapa menit, presentasi akan tersedia di https://endrasakya076-pixel.github.io/presentasi

2. Menjalankan lokal:
   - Buka file docs/index.html di browser.
   - Atau install reveal-md dan jalankan: `npx reveal-md docs/slides.md -w`

Lisensi

Lisensi ada pada file LICENSE (MIT). Jika Anda ingin lisensi lain, beri tahu saya.