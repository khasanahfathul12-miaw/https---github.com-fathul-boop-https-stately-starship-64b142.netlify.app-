# Product Requirements Document (PRD)

## 1. Informasi Produk

| Item | Detail |
| --- | --- |
| Nama produk | My Portfolio Website |
| Jenis produk | Website personal portfolio |
| Pemilik | Fathul Khasanah |
| Profil pemilik | Siswi SMK N 1 Rembang, jurusan Rekayasa Perangkat Lunak |
| Versi | 1.0 |
| Status | Perencanaan |

## 2. Deskripsi Produk

My Portfolio Website adalah website pribadi untuk memperkenalkan Fathul Khasanah dan menampilkan kemampuan, pengalaman PKL, sertifikat, serta proyek yang dibuat selama belajar Rekayasa Perangkat Lunak (RPL).

Website ini menjadi media profesional untuk menunjukkan hasil belajar di bidang pengembangan web dan mendukung pencarian pengalaman kerja maupun peluang lainnya.

## 3. Latar Belakang

Sebagai siswi RPL, dibutuhkan media yang lebih menarik dan mudah diakses daripada dokumen biasa untuk menampilkan kemampuan dan hasil proyek. Karya yang belum terdokumentasi dengan baik akan lebih sulit ditunjukkan kepada recruiter, guru, maupun pengunjung lain.

Solusinya adalah website portfolio yang menyatukan profil, keahlian, proyek, pengalaman, sertifikat, dan informasi kontak dalam satu halaman yang modern dan responsif.

## 4. Tujuan Produk

### Tujuan Utama

Membangun website portfolio modern untuk memperkenalkan diri dan menunjukkan kemampuan di bidang teknologi.

### Tujuan Khusus

- Menampilkan profil pribadi secara profesional.
- Menampilkan kemampuan pemrograman dan tools yang dikuasai.
- Menampilkan proyek yang pernah dibuat beserta teknologinya.
- Mendokumentasikan pengalaman Praktik Kerja Lapangan (PKL).
- Menyediakan cara yang mudah dan aman untuk menghubungi pemilik portfolio.

## 5. Target Pengguna

| Pengguna | Kebutuhan |
| --- | --- |
| Recruiter / perusahaan | Menilai kemampuan, proyek, dan pengalaman calon pekerja. |
| Guru / pembimbing | Melihat perkembangan belajar dan hasil proyek siswa. |
| Teman / pengunjung umum | Mengenal karya serta perjalanan belajar pemilik portfolio. |

## 6. User Stories

- Sebagai pengunjung, saya ingin melihat profil pemilik website agar mengetahui siapa pembuat website.
- Sebagai pengunjung, saya ingin melihat daftar keahlian agar mengetahui teknologi yang dikuasai.
- Sebagai pengunjung, saya ingin melihat proyek yang pernah dibuat agar dapat menilai kemampuan pemilik.
- Sebagai pengunjung, saya ingin membaca pengalaman PKL agar mengetahui pengalaman praktik yang dimiliki.
- Sebagai pengunjung, saya ingin melihat sertifikat agar dapat mengetahui bukti pembelajaran pemilik.
- Sebagai pengunjung, saya ingin melihat kontak agar dapat menghubungi pemilik website.

## 7. Ruang Lingkup

### Termasuk dalam versi 1.0

- Website portfolio satu halaman dengan navigasi antarbagian.
- Konten profil, keahlian, proyek, pengalaman PKL, sertifikat, dan kontak.
- Tautan eksternal menuju proyek dan media sosial.
- Desain responsif dan animasi ringan.

### Di luar ruang lingkup versi 1.0

- Login atau dashboard pengelolaan konten.
- Formulir kontak yang menyimpan data di server.
- Fitur transaksi, keranjang belanja, atau pembayaran.
- Sistem backend dan basis data khusus portfolio.

## 8. Kebutuhan Fungsional

### 8.1 Navbar

Navbar menyediakan tautan ke bagian Home, Tentang Saya, Keahlian, Proyek, Pengalaman PKL, Sertifikat, dan Kontak.

- Navbar bersifat *sticky* agar tetap terlihat saat halaman digulir.
- Setiap tautan menggulir halaman secara halus ke bagian terkait.
- Pada layar kecil, navbar tampil dalam menu yang mudah digunakan.

### 8.2 Hero Section

Hero section menampilkan:

- Foto profil.
- Nama: **Fathul Khasanah**.
- Deskripsi singkat: “Siswi SMK jurusan Rekayasa Perangkat Lunak yang senang membangun website modern.”
- Tombol ajakan untuk melihat proyek.

### 8.3 Tentang Saya

Bagian ini berisi biodata singkat, pendidikan, jurusan, serta minat pada bidang teknologi dan pengembangan website.

### 8.4 Keahlian

Keahlian dikelompokkan dalam kategori berikut:

| Kategori | Keahlian |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP, MySQL |
| Tools | VS Code, Linux Ubuntu, GitHub, Netlify |

### 8.5 Proyek

Setiap kartu proyek minimal memuat nama proyek, deskripsi, teknologi, gambar pratinjau, dan tautan proyek bila tersedia.

Proyek awal yang ditampilkan:

**FlowerBeauty** — website toko bunga modern dengan katalog produk, detail produk, keranjang, checkout, dan dashboard admin.

### 8.6 Pengalaman PKL

Bagian pengalaman PKL menampilkan:

- Tempat: **PT Perwira Media Solusi**.
- Kegiatan: instalasi Ubuntu, belajar dasar Linux, mempelajari LAMP, menggunakan VS Code, membuat website, dan mengunggah website ke Netlify.

### 8.7 Sertifikat

Menampilkan sertifikat atau bukti pembelajaran dalam bentuk gambar/thumbnail, judul, dan keterangan singkat. Contoh: sertifikat PKL, kursus, dan pelatihan.

### 8.8 Kontak

Menyediakan tautan kontak berikut sesuai akun yang dimiliki pemilik:

- Email
- Instagram
- TikTok
- GitHub
- WhatsApp

Tautan eksternal dibuka dengan aman di tab baru.

## 9. Struktur Halaman

```text
My Portfolio Website
├── Navbar
├── Home / Hero
├── Tentang Saya
├── Keahlian
├── Proyek
│   └── FlowerBeauty
├── Pengalaman PKL
├── Sertifikat
├── Kontak
└── Footer
```

Footer memuat nama pemilik, tahun berjalan, dan tautan singkat ke media sosial atau GitHub.

## 10. Kebutuhan Desain UI/UX

| Elemen | Ketentuan |
| --- | --- |
| Tema | Dark mode premium |
| Background | `#08111F` |
| Card | `#111827` |
| Primary | `#3B82F6` |
| Accent | Cyan |
| Teks | Putih dengan kontras yang nyaman dibaca |
| Font | Poppins |
| Gaya | Modern, minimalis, profesional, dan responsif |

Desain menggunakan jarak antarbagian yang lega, kartu dengan *hover effect*, serta tombol yang jelas dan mudah diakses.

## 11. Animasi dan Interaksi

- *Fade in* saat elemen memasuki area tampilan.
- *Smooth scroll* saat pengguna memilih tautan navbar atau tombol.
- *Hover effect* pada kartu proyek, tombol, dan tautan.
- Animasi scroll ringan menggunakan AOS agar tidak mengganggu performa.
- Pengguna yang memilih pengurangan gerakan (*prefers-reduced-motion*) tetap dapat memakai website dengan nyaman.

## 12. Teknologi

| Kategori | Teknologi |
| --- | --- |
| Frontend | HTML5, CSS3, JavaScript |
| Library | AOS Animation |
| Tools | VS Code, Qoder, Qodex AI |
| Deployment | Netlify |
| Version control | GitHub |

## 13. Kebutuhan Non-Fungsional

### Responsif

Website harus tampil dan dapat digunakan dengan baik pada laptop, tablet, dan smartphone.

### Performa

- Halaman dimuat dengan cepat.
- Gambar dioptimalkan dan menggunakan ukuran yang sesuai.
- Kode terstruktur, mudah dirawat, dan bebas error di browser modern.

### Keamanan dan Privasi

- Tidak menampilkan data pribadi yang sensitif.
- Tautan kontak dan eksternal menggunakan URL yang valid serta aman.
- Informasi publik seperti email atau nomor WhatsApp hanya ditampilkan atas persetujuan pemilik.

### Aksesibilitas

- Teks memiliki kontras yang cukup pada tema gelap.
- Gambar penting memiliki teks alternatif.
- Navigasi dapat digunakan dengan keyboard.

## 14. Kriteria Penerimaan

Produk versi 1.0 dinyatakan siap ketika:

- Semua bagian pada struktur halaman tersedia dan dapat diakses dari navbar.
- Navbar tetap terlihat saat scroll dan navigasi berjalan dengan *smooth scroll*.
- Hero menampilkan nama, deskripsi, foto profil, dan tombol menuju proyek.
- Bagian keahlian, FlowerBeauty, pengalaman PKL, sertifikat, dan kontak terisi sesuai konten yang telah disiapkan.
- Tampilan berfungsi dengan baik pada layar mobile, tablet, dan desktop.
- Seluruh tautan proyek serta kontak yang tersedia dapat dibuka dengan benar.
- Tidak ada data pribadi sensitif yang dipublikasikan.

## 15. Rencana Rilis

1. Menyiapkan konten: foto profil, deskripsi, tautan, gambar proyek, dan sertifikat.
2. Membuat struktur HTML dan desain responsif dengan CSS.
3. Menambahkan interaksi JavaScript serta AOS Animation.
4. Menguji tampilan dan tautan pada perangkat desktop serta mobile.
5. Menerbitkan website melalui Netlify dan menyimpan kode pada GitHub.
