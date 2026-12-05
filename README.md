# Linktree

Halaman tautan pribadi (alternatif Linktree) milik **Toha Rizal Ahmad**: satu halaman berisi semua media sosial, kontak, toko, ID game, dan tautan dukungan.

## Isi halaman

- **Media sosial**: Instagram, Threads, TikTok, LinkedIn, Facebook, GitHub, Spotify, Discord
- **Kontak**: WhatsApp dan email (dengan tombol *Salin email*)
- **Toko**: Lynk.id
- **Game**: Steam, Epic Games, serta ID PUBG Mobile dan Mobile Legends (bisa disalin sekali klik)
- **Dukungan**: Saweria dan Trakteer

## Fitur

- Dibuat dengan HTML, CSS, dan JavaScript murni, tanpa framework atau proses build
- Animasi muncul saat kartu masuk layar (IntersectionObserver)
- Tombol salin ke clipboard, dengan cadangan seleksi teks bila clipboard tidak didukung
- Tampilan menyesuaikan layar ponsel

## Struktur

```
index.html   # struktur halaman dan daftar tautan
style.css    # tampilan dan animasi
script.js    # animasi muncul, penyesuaian layar ponsel, tombol salin
img/         # foto profil, sampul, dan ikon
```

## Menjalankan

Buka `index.html` langsung di browser, atau jalankan server lokal:

```bash
python3 -m http.server 8000
```

lalu buka `http://localhost:8000`. Untuk online, cukup unggah ke GitHub Pages atau hosting statis lain.

## Mengubah tautan

Edit atribut `href` pada elemen `<a class="soc-card ...">` di `index.html`, dan ganti gambar di folder `img/` bila perlu.
