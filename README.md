# Latihan Bikin Video Jualan Pakai Repo

Latihan gratis dari [murdi.art](https://murdiart-gratis.netlify.app). Di sini kamu belajar membuat video jualan 15 detik (ukuran Reels, TikTok, dan Shorts) dengan **HyperFrames**, repo open source untuk mengubah HTML menjadi video. Semuanya dari browser, tanpa memasang apa pun di laptop.

**Yang kamu butuhkan:** akun GitHub gratis dan laptop atau komputer. Bisa dari HP, tapi layarnya terlalu kecil untuk mengedit.

**Hasil akhir:** satu file video MP4 berisi produkmu sendiri, siap diunggah.

---

## Mulai di sini (sekali saja)

1. Masuk ke GitHub. Belum punya akun? Daftar gratis di github.com.
2. Di halaman repo ini, ketuk tombol hijau **Use this template**, lalu pilih **Create a new repository**.
3. Isi **Repository name** dengan `video-jualan-ku`, biarkan pilihan lainnya, lalu ketuk **Create repository**.
4. Di repo barumu, ketuk tombol hijau **Code**, pilih tab **Codespaces**, lalu ketuk **Create codespace on main**.
5. Tunggu sekitar 3 sampai 5 menit. Codespaces sedang memasang semua alat untukmu. Selesai kalau di bawah ada jendela **Terminal** yang siap diketik.

> **Hemat kuota.** Akun GitHub gratis dapat 120 core hour Codespaces per bulan, setara 60 jam dengan mesin 2 core. Selesai latihan, buka github.com/codespaces, ketuk tanda **...** di codespace-mu, lalu pilih **Stop codespace**.

---

## Latihan 1: Video pertamamu

**Tujuan:** merasakan alurnya dari awal sampai jadi MP4.

1. Ketuk di jendela **Terminal**, ketik perintah ini, lalu tekan Enter:
   ```
   npm run render
   ```
2. Tunggu sekitar 1 menit sampai muncul tulisan selesai.
3. Di panel kiri muncul file `video-jualan.mp4`. Klik kanan file itu, lalu pilih **Download**.

**Berhasil kalau:** video 15 detik Keripik Bu Sari terputar di laptopmu.

---

## Latihan 2: Ganti tulisan dan warna

**Tujuan:** video yang sama, tapi berisi usahamu.

1. Buka file `index.html` dari panel kiri.
2. Cari tulisan `LATIHAN 2` (tekan Ctrl+F, atau Cmd+F di Mac).
3. Ganti kalimat pembuka, tiga keunggulan, harga, dan cara pesan dengan milikmu. Ganti juga `@namaakunmu` di bagian bawah.
4. Di bagian atas, ganti tiga kode warna. Contoh `#0F3D2E` untuk hijau tua.
5. Mau lihat hasilnya tanpa render? Ketik `npm run dev` di Terminal. Ketuk **Open in Browser** yang muncul di pojok kanan bawah. Pratinjaunya ikut berubah setiap kamu menyimpan file. Tekan Ctrl+C di Terminal untuk menutupnya.
6. Ketik `npm run render` lagi, lalu unduh videonya.

**Tips:** kalimat yang terlalu panjang akan keluar dari layar. Usahakan tiap keunggulan di bawah 35 huruf.

---

## Latihan 3: Pakai foto produkmu

**Tujuan:** produk di video adalah produkmu sendiri.

1. Siapkan foto produk dengan latar polos. Foto dari HP sudah cukup.
2. Seret foto itu dari laptop ke folder `assets` di panel kiri.
3. Klik kanan fotonya, pilih **Rename**, lalu ganti namanya jadi `produk.jpg` (atau `produk.png` kalau fotomu PNG).
4. Di `index.html`, cari `LATIHAN 3`. Ganti `assets/produk.svg` menjadi `assets/produk.jpg`.
5. Ganti juga nama produk dan kalimat di bawahnya.
6. Render lagi.

**Kalau fotonya tidak muncul:** nama file harus sama persis, termasuk huruf besar dan kecil. `Produk.JPG` berbeda dengan `produk.jpg`.

---

## Latihan 4: Tambah adegan baru

**Tujuan:** memahami cara kerja waktu di HyperFrames. Kita tambah adegan ulasan pembeli di detik 15 sampai 19.

1. Di `index.html`, cari tulisan `LATIHAN 4: adegan baru ditaruh di sini`. Tempel ini tepat di bawahnya:
   ```html
         <section id="adegan5" class="clip" data-start="15" data-duration="4" data-track-index="0">
           <div class="kecil" style="margin:0 0 30px">Kata pembeli</div>
           <div class="besar" id="ulasan" style="font-size:54px">"Rapat jadi lebih santai, keyboard tetap bersih."</div>
           <div class="kecil" id="pengulas">Rina, Jakarta</div>
         </section>
   ```
2. Cari `LATIHAN 4: animasi adegan baru`. Tempel ini tepat di bawahnya:
   ```js
         tl.from("#ulasan", { y: 60, opacity: 0, duration: 0.7, ease: "power3.out" }, 15.2);
         tl.from("#pengulas", { opacity: 0, duration: 0.5 }, 15.9);
   ```
3. Video sekarang 19 detik. Ganti dua angka `data-duration="15"` menjadi `19`, yaitu di baris `data-composition-id="main"` dan di baris `<audio`.
4. Ketik `npm run check`. Kalau tertulis **Check passed**, render lagi.

**Yang perlu dipahami:** `data-start` itu detik mulai, `data-duration` itu lamanya. Angka terakhir di baris animasi adalah detik ke berapa animasinya mulai. Pakai ulasan asli dari pembelimu, dengan izin mereka.

---

## Latihan 5: Minta AI yang menulis

**Tujuan:** mengubah video dengan bantuan AI gratis, tanpa menulis kode sendiri.

1. Buka `index.html`, tekan Ctrl+A lalu Ctrl+C untuk menyalin semuanya.
2. Buka ChatGPT, Claude, atau Gemini versi gratis. Tempel kalimat ini, lalu tempel isi file di bawahnya:
   ```
   Ini file video HyperFrames (HTML yang dirender jadi video). Tolong ubah supaya [TULIS PERMINTAANMU, misalnya: kalimat pembuka muncul huruf demi huruf seperti diketik]. Jangan ubah ukuran 1080x1920 dan jangan hapus baris window.__timelines. Kirim ulang file lengkapnya.
   ```
3. Salin jawaban AI, buka lagi `index.html`, tekan Ctrl+A, lalu tempel.
4. Ketik `npm run check`. Kalau ada error, salin pesan errornya ke AI yang sama dan minta diperbaiki.
5. Render, lalu unduh.

**Ide permintaan:** tulisan diketik huruf demi huruf, foto produk berputar pelan, latar berganti warna di tiap adegan, atau tambah stiker "PROMO" yang berkedip.

---

## Kalau macet

| Masalah | Coba ini |
|---|---|
| Render gagal atau tertulis error | Ketik `npm run check`, baca baris yang ditandai merah |
| Tertulis Chrome tidak ditemukan | Ketik `npx -y hyperframes@0.10.44 browser ensure` |
| Pratinjau tidak terbuka | Buka tab **Ports** di bawah, ketuk ikon bola dunia di baris 3002 |
| Codespace tidak bisa dibuat | Kuota gratis bulan ini mungkin habis. Tunggu bulan depan atau hapus codespace lama |

---

## Lisensi

- Template latihan ini boleh kamu pakai dan ubah untuk usahamu sendiri.
- HyperFrames berlisensi Apache 2.0, gratis termasuk untuk penggunaan komersial.
- Animasi memakai GSAP lewat CDN, dengan lisensi standar tanpa biaya dari GSAP.
- Huruf Plus Jakarta Sans berlisensi SIL Open Font License (lihat `assets/font/OFL-LICENSE.txt`).
- Musik `assets/musik.m4a` adalah musik orisinal murdi.art, bebas dipakai di videomu.
- Keripik Bu Sari adalah contoh rekaan.

Dibuat oleh murdi.art · PT Murdiart Digital Indonesia · [Free Product lainnya](https://murdiart-gratis.netlify.app) · [murdiart.com](https://murdiart.com)
