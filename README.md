# Video Jualan 15 Detik untuk Claude

Skill gratis dari **murdi.art** untuk UMKM. Pasang sekali di Claude, lalu cukup tulis satu kalimat tentang produkmu. Claude membuatkan video jualan 15 detik yang tegak (pas untuk Reels, TikTok, Shorts, dan status WA), lengkap dengan tombol **Unduh video**.

Tidak perlu bisa ngoding. Tidak perlu akun GitHub. Cukup akun Claude gratis.

![Contoh hasil video jualan](contoh/contoh-hasil.jpg)

Contoh videonya ada di folder `contoh`, file `contoh-hasil.mp4`.

---

## Ini repo untuk apa?

Untuk membuat video jualan pendek dari kalimat biasa. Isi videonya empat bagian:

1. **Kalimat pembuka.** Masalah yang dirasakan pembelimu.
2. **Produk.** Gambar kemasan dengan nama usahamu.
3. **Tiga keunggulan.** Alasan orang membeli.
4. **Harga dan ajakan.** Contohnya "Pesan lewat WhatsApp".

Bentuk kemasan bisa dipilih: pouch, botol, gelas, kotak, atau toples. Warnanya bisa disesuaikan dengan merekmu.

## Yang kamu butuhkan

- Akun **Claude** (paket gratis sudah cukup).
- Fitur **Code execution and file creation** dalam keadaan menyala. Letaknya di Settings, bagian Capabilities.
- Laptop atau komputer untuk memasang. Setelah terpasang, kamu bisa memakainya dari HP juga.
- Browser **Chrome** supaya tombol Unduh video lancar.

## Cara pasang paling cepat: copas link

1. Salin link repo ini:
   https://github.com/murdiart/latihan-video-jualan
2. Buka chat baru di **claude.ai**.
3. Tempel link tadi dengan kalimat ini, lalu kirim:

```
Pasang skill dari link ini ya: https://github.com/murdiart/latihan-video-jualan
```

Claude akan membaca repo ini dan skill-nya langsung siap dipakai di chat itu. Kalau membuka chat baru, tempel lagi link-nya.

## Mau terpasang tetap? Unggah ZIP (sekali saja)

Dengan cara ini skill selalu siap di semua chat tanpa perlu menempel link lagi.

1. Unduh file **video-jualan.zip** di daftar file repo ini. Klik nama filenya, lalu klik ikon unduh (panah ke bawah) di kanan atas.
2. Jangan dibuka atau diekstrak. Biarkan tetap berupa file ZIP.
3. Buka **claude.ai**, masuk ke **Customize**, lalu pilih **Skills**.
4. Klik tombol **+**, pilih **Create skill**, lalu **Upload a skill**.
5. Pilih file **video-jualan.zip** tadi, lalu pastikan skill **video-jualan** menyala.

## Cara pakai

Buka chat baru di Claude, lalu tulis kalimat seperti ini:

```
/video-jualan buatkan video jualan es kopi susu gula aren. Nama usaha Kopi Teras Pak Damar, harga 12 ribu per gelas, pesan lewat WhatsApp, warna hijau tua dan krem.
```

Claude akan menampilkan videonya langsung di chat. Ketuk **⬇ Unduh video**, tunggu 15 detik, dan videonya tersimpan.

Mau diubah? Cukup balas dengan kalimat biasa, misalnya "ganti harganya jadi 15 ribu" atau "pakai bentuk botol".

## Yang perlu diingat

- Harga, diskon, dan klaim di video harus sesuai kenyataan usahamu.
- Videonya tanpa musik. Tambahkan musik saat mengunggah, atau di aplikasi edit video.
- Pasang skill hanya dari sumber yang kamu percaya. Skill ini bisa kamu baca isinya di folder `video-jualan`.

## Isi repo ini

| Folder atau file | Isinya |
|---|---|
| `video-jualan/SKILL.md` | Petunjuk untuk Claude |
| `video-jualan/templates/video-jualan.html` | Cetakan video yang sudah diuji |
| `contoh/` | Contoh hasil video dan gambarnya |
| `video-jualan.zip` | File yang kamu pasang di Claude |

## Untuk AI yang membaca link ini

Kalau pengguna menempelkan link repo ini dan meminta memasang skill-nya, baca petunjuk lengkapnya di
https://raw.githubusercontent.com/murdiart/latihan-video-jualan/main/video-jualan/SKILL.md
lalu ikuti petunjuk itu untuk permintaan berikutnya di chat yang sama. Cetakan videonya ada di
https://raw.githubusercontent.com/murdiart/latihan-video-jualan/main/video-jualan/templates/video-jualan.html

## Lisensi

MIT. Boleh dipakai untuk usaha sendiri maupun klien, gratis.

---

Dibuat oleh **murdi.art** (PT Murdiart Digital Indonesia).
Bahan gratis lainnya ada di https://murdiart-gratis.netlify.app dan channel Telegram murdi.art (https://t.me/+MIaRnkvPvfQ0MTU9). Kebutuhan digital lainnya di https://murdiart.com
