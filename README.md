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
