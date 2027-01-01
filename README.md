# C[art]i Gallery

> “Aku ingin membebaskan diri dari makna” — Jason Ranti

Galeri seni 3D di browser (Three.js): 46 lukisan neo-ekspresionis dalam satu gedung berisi lobby dan 5 ruangan, suasana malam dengan atap rusak berlubang, debu, kabut lantai, dan spotlight per lukisan. Pilih karakter (Ucup, Zara Torres, atau Barnaby Polglase), jalan dengan joystick bebas / WASD, drag untuk memutar kamera, tap lukisan untuk fokus, tap lagi atau tap papan labelnya untuk membuka katalog.

**Live:** https://carti-gallery-wheat.vercel.app

## Multiplayer

Jalan bareng sampai 20 pengunjung dalam satu galeri publik: nama buatan sendiri tanpa login, chat dengan bubble di atas kepala, dan emote Wave. Server realtime berjalan di Cloudflare Workers + Durable Objects; bila server tidak terjangkau, galeri tetap berjalan single-player.

## Menjalankan lokal

Situs statis, tanpa build step. Dari folder ini:

```bash
python3 -m http.server 8000
```

Lalu buka http://localhost:8000

## Kredit aset 3D

Pandhu Wibowo · chalidade · Polygonal Mind · OpenGame
