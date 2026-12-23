# monopoli-backend

Server otoritatif untuk **Monopoli Kota**, game monopoli multiplayer real-time yang dimainkan dari HP. Semua aturan permainan (giliran, dadu, properti, sewa, kartu Kesempatan/Dana Umum, penjara) diproses di server, jadi klien tidak bisa curang.

Frontend-nya ada di repo terpisah: [monopoli-frontend](https://github.com/andreputrawan/monopoli-frontend).

## Fitur

- Room dengan kode gabung, lobby, dan kick pemain
- Papan 40 petak kota-kota dunia, grup warna, rumah, sewa bertingkat
- Kartu Kesempatan & Dana Umum
- Timer giliran dan penanganan pemain disconnect/abandon
- Health check di `/` dan `/healthz`

## Tech stack

Node.js (≥18) · Express · Socket.IO

## Menjalankan

```bash
npm install
npm start
```

Server berjalan di port dari environment `PORT` (default mengikuti platform hosting).

## Konfigurasi

| Variabel | Keterangan |
|---|---|
| `PORT` | Port server |
| `FRONTEND_ORIGIN` | Origin frontend yang diizinkan CORS, pisahkan dengan koma jika lebih dari satu |

## Lisensi

MIT
