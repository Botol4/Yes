# MangaVerse

MangaVerse adalah website membaca manga berbasis MangaDex API dengan
music player berbasis YouTube.

## Fitur

- MangaDex API
- Search manga
- Manga detail
- Cover manga
- Genre
- Status
- Tahun rilis
- Chapter list
- Reader MangaDex@Home
- Webtoon mode
- Page mode
- Next chapter
- Previous chapter
- Fullscreen
- Reader progress
- Fit width
- Library
- Favorite
- History
- LocalStorage
- Responsive mobile
- Dark theme
- YouTube music search
- YouTube player
- Playlist sementara
- Shuffle
- Repeat
- Next music
- Previous music
- Volume control
- Backend API proxy
- Cache
- Error handling
- Loading state

## Requirement

Node.js versi 20 atau lebih baru.

## Instalasi

Clone atau download project.

Masuk folder:

    cd MangaVerse

Install dependency:

    npm install

Buat file `.env`:

    cp .env.example .env

Windows:

    copy .env.example .env

Isi:

    PORT=3000
    MANGADEX_BASE=https://api.mangadex.org
    YOUTUBE_API_KEY=API_KEY_KAMU

Kemudian jalankan:

    npm start

Buka:

    http://localhost:3000

## Development

Gunakan:

    npm run dev

Server otomatis restart ketika file berubah.

## YouTube

Project menggunakan:

- YouTube Data API v3 untuk pencarian.
- YouTube IFrame Player API untuk playback.

API key YouTube hanya berada di backend.

Jangan menaruh API key secara langsung di:

- index.html
- app.js
- music.js
- browser frontend lainnya

## Struktur

    MangaVerse/
    ├── package.json
    ├── .env.example
    ├── server.js
    ├── README.md
    └── public/
        ├── index.html
        ├── app.css
        ├── app.js
        ├── api.js
        ├── storage.js
        ├── ui.js
        ├── music.js
        └── reader.js

## Catatan

MangaDex dapat menerapkan rate limit.

Jangan melakukan request API secara berlebihan.

Reader mengambil gambar chapter langsung dari MangaDex@Home sesuai
informasi server yang diberikan MangaDex.