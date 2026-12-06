# Portofolio — Bhas

Satu file `index.html` berisi HTML, CSS, dan JavaScript. Tidak perlu install
apa pun, tidak perlu build.

## Cara membuka

Klik dua kali `index.html`, atau jalankan server lokal:

```bash
cd portofolio
python3 -m http.server 8000
```

Lalu buka <http://localhost:8000> di browser.

## Yang perlu diganti

Cari komentar `GANTI` di `index.html` (Ctrl+F), lalu sesuaikan:

| Bagian | Yang diubah |
| --- | --- |
| `<title>` & meta `description` | Nama dan deskripsi singkat untuk Google |
| Foto profil | Taruh di `assets/foto.jpg` (lihat bagian di bawah) |
| Hero `<h1>` | Nama dan kalimat pembuka |
| `bhaskorowa@gmail.com` | Email kontak (ada di 3 tempat) |
| `https://github.com/h4ck3r-kunimut` | URL GitHub |
| `https://www.instagram.com/bhazz.cs/` | URL Instagram |
| Bagian Tentang | Cerita singkat tentang kamu |
| Keahlian | Teknologi yang benar-benar kamu pakai |
| Proyek | Judul, deskripsi, tag, dan link `href="#"` diganti URL proyek |
| Pengalaman | Tahun, peran, dan deskripsi |
| Statistik | Angka tahun/proyek/teknologi |

Nama "Bhas" dipakai sebagai tebakan dari nama folder. Ganti kalau perlu —
ada di judul, hero, footer, dan kartu kode (`profil.js`).

## Menambahkan foto

Kartu di hero sudah menyiapkan tempat foto:

1. Simpan fotomu sebagai **`assets/foto.jpg`**
   (folder `assets/` sudah dibuat).
2. Foto persegi (1:1) paling pas. Minimal 800 × 800 px, ukuran di bawah
   ±500 KB supaya cepat dibuka.
3. Ganti juga teks `alt="Foto Bhas"` di `index.html` dengan deskripsi fotomu.
4. Kalau wajahmu tidak di tengah, atur posisi crop di CSS:

   ```css
   .portrait img{ object-position:50% 30%; } /* 50% horizontal, 30% vertikal */
   ```

Pakai PNG/WebP? Ubah `src="assets/foto.jpg"` menjadi file yang sesuai.

Selama foto belum ada, kartu otomatis menampilkan monogram **B** — jadi tidak
akan muncul ikon gambar rusak.

## Ganti warna aksen

Di bagian atas CSS (`:root`):

```css
--accent:#c9f25f;   /* warna utama (lime) */
--accent-2:#8b6cff; /* warna gradien kedua (violet) */
```

Ganti dua nilai itu untuk mengubah seluruh nuansa situs. Tema terang punya
blok `html[data-theme="light"]` sendiri.

## Publikasi (gratis)

**GitHub Pages** (sudah disiapkan):
- Repo: <https://github.com/h4ck3r-kunimut/h4ck3r-kunimut.github.io>
- Situs: <https://h4ck3r-kunimut.github.io/>
- Setiap push ke branch `main` otomatis memperbarui situs.

Perintah update setelah edit:

```bash
cd ~/portofolio
git add -A
git commit -m "Update portofolio"
git push
```

**Netlify Drop** (alternatif):
1. Buka <https://app.netlify.com/drop>
2. Seret folder `portofolio` ke halaman itu
3. Selesai, dapat URL

**Vercel**: import repo, framework "Other", tanpa build command.

## Catatan

- Font diambil dari Google Fonts. Tanpa internet, browser memakai font sistem
  (tetap rapi, hanya beda tampilan).
- Tema gelap/terang disimpan di `localStorage`.
- Semua animasi dimatikan otomatis jika pengguna mengaktifkan
  "reduce motion" di sistem.
- Tautan proyek masih `#`. Ganti dengan URL asli atau hapus kartunya.

## Struktur

```
portofolio/
├── index.html
├── assets/
│   └── foto.jpg   ← fotomu di sini
├── .gitignore
├── .nojekyll
└── README.md
```
