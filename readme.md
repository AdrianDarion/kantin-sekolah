# Kantin Darion

Kantin Darion adalah kantin sekolah fiktif yang kami buat untuk tugas SAS Pemrograman Web Dasar. Di website ini ada informasi tentang kantin, daftar menu, harga, galeri, dan kontak. Kami membuat website ini menggunakan HTML dan CSS.

Link GitHub: https://github.com/AdrianDarion/kantin-sekolah

## 1. Konsep Usaha

- Nama usaha: Kantin Darion
- Jenis usaha: kantin-sekolah
- Slogan: Comfort Food for All of Us
- Lokasi: Jl. Taman Belajar No. 12, Pontianak (fiktif)
- Tahun berdiri: 2026
- Pendiri: Bapak Darion (fiktif)
- Target pelanggan: Siswa, guru, dan warga sekolah
- Jam buka: Senin sampai Jumat, pukul 07.00-15.00 WIB

Kantin Darion menyediakan makanan dan minuman dengan harga yang cocok untuk pelajar. Kami memilih konsep kantin sekolah karena dekat dengan kegiatan sehari-hari siswa. Salah satu menu yang kami tampilkan di halaman Beranda adalah Nasi Goreng Darion dengan harga Rp13.000.

Warna utama website kami ada tiga:

- Cokelat (`#92542e`), karena cocok dengan tema makanan dan memberi kesan hangat.
- Krem (`#f8ebc9`), supaya tampilan tidak terlalu polos.
- Putih gading (`#fffdf8`), supaya tulisan mudah dibaca.

## 2. Anggota Kelompok dan Pembagian Tugas

1. Adrian Darion (Anggota 1): membuat struktur awal folder, halaman Beranda dan Kontak, CSS untuk kedua halaman, serta membantu mengatur GitHub kelompok.
2. Riviera Alice Xavier (Anggota 2): membuat halaman Tentang Kami dan Galeri beserta CSS-nya, dan juga mencari foto produk serta membuat gambar.
3. Ivan (Anggota 3): membuat halaman Menu dan Harga/Paket beserta CSS-nya.

Kami mengerjakan halaman masing-masing lewat branch GitHub, kemudian melakukan commit, push, dan pull request supaya hasil pekerjaan bisa digabungkan ke branch `main`.

## 3. Cara Menjalankan Website

1. Download atau clone repository GitHub kami.
2. Buka folder `kantin-sekolah` menggunakan VS Code.
3. Buka `index.html`.
4. Klik **Open with Live Server** untuk melihat websitenya di browser.
5. Gunakan menu navigasi untuk membuka halaman lain.

Waktu mengerjakan tugas, kami menyimpan folder proyek di `C:\laragon\www\kantin-sekolah`. Laragon kami pakai untuk mengatur folder proyek dan membuka CMD, sedangkan tampilan website kami lihat memakai Live Server di VS Code. Website ini juga bisa dibuka langsung lewat `index.html` karena hanya memakai HTML dan CSS.

Form di halaman Kontak masih berupa tampilan, jadi belum benar-benar mengirim pesan.

## 4. Struktur Folder

```text
kantin-sekolah/
├── index.html
├── README.md
├── assets/
│   └── images/
│       ├── logo/
│       ├── hero/
│       ├── about/
│       ├── products/
│       └── gallery/
├── pages/
│   ├── about.html
│   ├── products.html
│   ├── pricing.html
│   ├── gallery.html
│   └── contact.html
└── styles/
    ├── global.css
    ├── index.css
    ├── about.css
    ├── products.css
    ├── pricing.css
    ├── gallery.css
    └── contact.css
```

Folder `pages` digunakan untuk menyimpan halaman selain Beranda. Folder `styles` berisi CSS, sedangkan `assets/images` digunakan untuk gambar. File `global.css` dipakai bersama di semua halaman.

## 5. Sumber Gambar

Kalau gambar berasal dari internet, kami mencantumkan link asalnya. Kalau logo dibuat dengan bantuan AI atau aplikasi desain, kami menulis keterangannya dengan jujur.

| Nama gambar | Sumber |
| --- | --- |
| `canteen-darion-logo.jpg` | dibuat menggunakan canva |
| `front-view-canteen-darion.jpg` | dibuat dengan bantuan Gemini AI |
| `dininghall-canteen-darion.jpg` | dibuat dengan bantuan Gemini AI  |
| `servingcentre-canteen-darion.jpg` | dibuat dengan bantuan Gemini AI  |
| `fried-rice.jpg` | diambil dari internet https://dcostseafood.id/product/nasi-goreng-spesial/  |
| `fried-noodle.jpg` | diambil dari internet https://allofresh.id/blog/cara-membuat-mie-goreng/  |
| `ice-tea.jpg` | diambil dari internet https://sumbarfokus.com/penjelasan-fakta-es-teh/  |
| `fresh-vegetables.jpg` | dibuat dengan bantuan Gemini AI (foto wajah setiap anggota kelompok yang digunakan sudah diberi izin oleh anggota kelompok) |
| `chef-adrian.jpg` | dibuat dengan bantuan Gemini AI (foto wajah setiap anggota kelompok yang digunakan sudah diberi izin oleh anggota kelompok) |
| `washing-dishes.jpg` | dibuat dengan bantuan Gemini AI (foto wajah setiap anggota kelompok yang digunakan sudah diberi izin oleh anggota kelompok) |

## 6. Kendala Selama Pengerjaan dan Solusinya

1. **Link navbar sempat salah.** Waktu awal membuat Beranda, beberapa link belum sesuai nama file HTML. Setelah dicek, kami menggantinya dengan nama file yang benar supaya bisa dibuka.
2. **Ada informasi kantin yang tidak sama.** Di Beranda sempat tertulis tahun berdiri 2024, padahal seharusnya 2026. Saya memperbaikinya supaya sama dengan informasi di halaman lain.
3. **Teman kelompok sempat tidak bisa push ke GitHub.** Saat Riviera mencoba push, muncul error 403. Setelah izin collaborator diperiksa dan diperbaiki, dia bisa melanjutkan pekerjaannya.
4. **Ada CSS yang sudah tidak dipakai.** Saya menghapus tulisan catatan formulir di halaman Kontak, tetapi CSS `.form-note` masih tertinggal. Setelah mendapat masukan dari guru, saya menghapus CSS tersebut.

## 7. Penggunaan AI
(Riviera) Saya menggunakan bantuan AI bukan hanya untuk membuat gambar, tetapi saya juga meminta bantuan AI dalam mengajari saya bagaiman mengubah nama branch yang salah 'rename', karena di github saya tidak ada tombol rename jadi saya ubah dari terminal. 
(ivan) Saya mengunakan ai dalam banyak hal untuk membantu saya dalam memasukan beberapa bagian dan meminta saran akan beberapa hall yang saya perlukan untuk mengerjakan bagian saya

## 8. Refleksi Anggota

### Anggota 1 - Adrian Darion

Menurut saya, bagian yang lumayan sulit adalah saat mengatur GitHub, terutama branch, commit, push, dan pull request. Awalnya saya masih bingung dengan urutannya, tetapi setelah mencoba beberapa kali saya jadi lebih paham cara menggabungkan pekerjaan kelompok. Saya juga belajar memperbaiki HTML dan CSS berdasarkan masukan dari guru.

### Anggota 2 - Riviera

Dalam membuat halaman Tentang Kami dan Galeri, hal yang cukup sulit bagi saya adalah mengatur tata letak grid agar variasi ukuran tetap rapi dan terlihat lebih bagus. Saya juga mengalami kesulitan saat mengubah nama branch, sehingga saya meminta bantuan GPT AI, tetapi sangat banyak code yang diberikan gagal sehingga harus saya coba dan cari mana yang benar dan bisa untuk mengubah nama branch menjadi benar. Dari semua yang telah saya kerjakan, saya belajar pentingnya ketelitian serta membaca panduan selengkap mungkin tanpa tertinggal, sehingga banyak yang harus saya ubah kembali.

### Anggota 3 - Ivan
Dalam memasukan data, dan meng upload ke git hub serta di proses commit, saya juga kesusahan dalam memasukan code code serta kesusahan dalam css, saya di bantu dengan kedua teman saya dan saya dapat menyelesaikan bagian yang menjadi tugas saya.

