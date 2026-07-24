# RawFetch · Gyx Studio

Web tool untuk mengambil kode dari GitHub Raw URL dan menyimpannya sebagai file `.txt`.

## 📁 Struktur Folder

```
rawfetch/
├── index.html          ← File utama (satu-satunya HTML)
├── README.md           ← Dokumentasi ini
└── assets/
    ├── music.mp3       ← File musik background (loop) — isi sendiri
    └── click.mp3       ← Sound efek klik — isi sendiri
```

## 🎵 Cara Menambahkan Musik

1. Siapkan file audio format `.mp3`
2. Rename jadi `music.mp3` (untuk background) dan `click.mp3` (untuk suara klik)
3. Letakkan di folder `assets/`
4. Selesai — tidak perlu ubah kode apapun

## 🚀 Deploy ke GitHub Pages

1. Upload semua file ke repo GitHub kamu
2. Buka **Settings → Pages**
3. Source: pilih branch `main`, folder `/root`
4. Klik **Save** → tunggu beberapa menit
5. Website live di `https://username.github.io/rawfetch`

## ✨ Fitur

- Fetch konten dari `raw.githubusercontent.com`
- Preview 30 baris pertama sebelum download
- Download sebagai file `.txt`
- Salin semua ke clipboard
- Riwayat 5 URL terakhir (localStorage)
- Musik background + tombol on/off
- Sound klik + efek burst animasi
- Watermark Gyx Studio

## ⚠️ Catatan

- Hanya mendukung repo **publik**
- URL harus format `raw.githubusercontent.com`
- File musik tidak disertakan — tambahkan sendiri
