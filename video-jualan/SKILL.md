---
name: video-jualan
description: Membuat video jualan 15 detik tegak (9:16) untuk Reels, TikTok, Shorts, dan status WA dari satu kalimat tentang produk UMKM, lengkap dengan tombol "Unduh video". Pakai setiap kali pengguna minta video jualan, video promosi produk, video iklan pendek, konten jualan untuk produk makanan, minuman, kerajinan, atau jasa, walau tidak menyebut kata "skill" atau "template".
---

# Video Jualan

Skill ini membuat video jualan 15 detik dalam empat adegan: kalimat pembuka (masalah pembeli), produk, tiga keunggulan, lalu harga dan ajakan. Kodenya sudah jadi dan sudah diuji di `templates/video-jualan.html`. Tugasmu hanya mengisi bagian `CONFIG` dari kalimat pengguna, lalu memberikan file HTML utuh.

Kenapa begini: kalau kode video ditulis ulang setiap kali, hasilnya berubah-ubah dan sering rusak. Dengan template, hasil tiap orang rapi dan sama bagusnya, termasuk di akun Claude gratis.

## Alur kerja

1. **Pastikan empat hal ini ada**: nama usaha, produk, harga, dan cara pesan. Kalau ada yang belum disebut, tanyakan sekaligus dalam satu pesan pendek. Kalau pengguna minta langsung dibuat saja, isi dengan contoh yang masuk akal lalu sebutkan bagian mana yang masih contoh.
2. **Baca template sampai habis** dengan alat baca file. Kalau skill ini dibaca lewat link (tidak dipasang), ambil template dari https://raw.githubusercontent.com/murdiart/latihan-video-jualan/main/video-jualan/templates/video-jualan.html
3. **Isi `CONFIG`.**
   - `pembuka` dan `sorot`: satu kalimat tentang masalah pembeli, bukan tentang produk. Kata terakhir yang paling "nyelekit" ditaruh di `sorot`. Contoh: pembuka "Lapar tengah malam tapi", sorot "malas masak?".
   - `keunggulan`: tepat tiga, ditulis dari sudut pembeli (apa untungnya buat mereka), masing-masing maks 34 karakter.
   - `bentuk`: pilih yang paling mirip kemasan produk. `pouch` untuk keripik, kopi bubuk, makanan ringan. `botol` untuk sambal, minuman botol, minyak. `gelas` untuk minuman gelas, es, kopi susu. `kotak` untuk kue, sabun, kerajinan, jasa. `toples` untuk kue kering, sambal toples, camilan toples.
   - `warna`: kalau pengguna menyebut warna merek, pakai itu. Kalau tidak, pilih latar gelap dan aksen terang supaya tulisan mudah dibaca.
   - Patuhi batas panjang teks di komentar `CONFIG`. Teks yang terlalu panjang akan terpotong.
4. **Berikan file HTML utuh.** Salin seluruh isi template apa adanya dan ubah **hanya** isi blok di antara `UBAH DI SINI` dan `SELESAI`. Tampilkan sebagai artifact HTML supaya langsung bergerak di chat. Kalau artifact tidak tersedia, berikan sebagai file `.html` dengan nama jelas, misalnya `video-jualan-keripik-bu-sari.html`.
5. **Tutup dengan cara menyimpan video** (bagian di bawah), singkat saja.
6. **Revisi.** Kalau pengguna minta ganti tulisan, harga, warna, atau bentuk kemasan, ubah `CONFIG` saja lalu berikan file utuh yang baru.

## Aturan isi

- Bahasa Indonesia sehari-hari untuk semua tulisan di layar.
- Tanpa merek dan logo asli selain usaha milik pengguna sendiri.
- Harga, diskon, dan klaim hanya dari pengguna. Kalau kamu memakai angka contoh, katakan bahwa itu contoh dan wajib diganti sebelum diunggah.
- Jangan mengarang klaim kesehatan atau hasil ("pasti laris", "menyembuhkan").
- Jangan menambah gambar atau font dari internet. Template sengaja dibuat tanpa file luar supaya bisa jalan di mana saja.

## Cara menyimpan jadi video (sampaikan ke pengguna)

1. Buka hasilnya layar penuh.
2. Ketuk tombol **⬇ Unduh video** di pojok kanan bawah. Tunggu 15 detik sampai tulisannya berubah jadi "Tersimpan".
3. Videonya tersimpan di folder unduhan. Paling lancar di Chrome. Kalau tombolnya tidak jalan di HP, buka file HTML-nya di Chrome laptop.
4. Tambahkan musik di aplikasi edit video atau langsung saat mengunggah Reels, TikTok, atau Shorts.
