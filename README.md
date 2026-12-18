# Dokumentasi Proyek Capstone

Repositori ini digunakan untuk mengelola dokumentasi, hasil pengerjaan, kode sumber, dan bukti kegiatan dari tiga **Learning Path (LP)**, yaitu **Fullstack Developer**, **AI Engineer**, dan **Data Scientist**. Setiap LP memiliki direktori tersendiri agar hasil pekerjaan, dokumentasi, dan bukti pendukung mudah ditemukan serta diperiksa.

Dokumentasi ini menjadi panduan utama untuk mengetahui ruang lingkup setiap LP, struktur repositori, serta lokasi penyimpanan bukti kegiatan. Bukti harus disimpan pada folder LP yang sesuai, bukan dikumpulkan secara acak di direktori utama.

---

## Daftar Isi

1. [Gambaran Umum](#1-gambaran-umum)
2. [Tujuan Repositori](#2-tujuan-repositori)
3. [Struktur Direktori](#3-struktur-direktori)
4. [Pemetaan LP dan Lokasi Bukti](#4-pemetaan-lp-dan-lokasi-bukti)
5. [Ruang Lingkup Setiap LP](#5-ruang-lingkup-setiap-lp)
6. [Standar Penyimpanan Bukti](#6-standar-penyimpanan-bukti)
7. [Penamaan Berkas Bukti](#7-penamaan-berkas-bukti)
8. [Dokumentasi Setiap LP](#8-dokumentasi-setiap-lp)
9. [Alur Pengerjaan dan Pelaporan](#9-alur-pengerjaan-dan-pelaporan)
10. [Pengelolaan Git dan GitHub](#10-pengelolaan-git-dan-github)
11. [Keamanan dan Kerahasiaan](#11-keamanan-dan-kerahasiaan)
12. [Daftar Periksa Sebelum Pengumpulan](#12-daftar-periksa-sebelum-pengumpulan)
13. [Penutup](#13-penutup)

## 1. Gambaran Umum

Capstone ini mencakup tiga jalur pembelajaran yang memiliki fokus teknis berbeda, tetapi sama-sama menekankan penerapan pengetahuan untuk menyelesaikan permasalahan melalui teknologi.

- **Fullstack Developer:** pengembangan aplikasi dari sisi antarmuka, layanan sisi peladen, basis data, integrasi, hingga penerapan aplikasi.
- **AI Engineer:** pengembangan dan integrasi solusi berbasis kecerdasan buatan, termasuk pemrosesan masukan, pemanfaatan model, serta evaluasi keluaran.
- **Data Scientist:** pengumpulan, pembersihan, eksplorasi, analisis, visualisasi, dan pemodelan data.

Repositori ini berfungsi sebagai tempat terpusat untuk menyimpan hasil pengerjaan dan menunjukkan bukti aktivitas pada masing-masing jalur pembelajaran.

## 2. Tujuan Repositori

Repositori ini disusun untuk:

1. Mengelompokkan pekerjaan berdasarkan Learning Path.
2. Menyediakan dokumentasi yang menjelaskan tujuan, ruang lingkup, dan hasil setiap LP.
3. Menetapkan lokasi penyimpanan bukti agar mudah ditemukan oleh pembimbing atau penilai.
4. Menyimpan kode sumber, berkas pendukung, catatan pengujian, dan dokumentasi teknis.
5. Mempermudah pemeriksaan perkembangan serta penelusuran riwayat perubahan.
6. Menjaga agar bukti yang disertakan relevan dengan aktivitas dan hasil pengerjaan yang dilaporkan.

## 3. Struktur Direktori

Struktur repositori yang digunakan:

```text
capstone/
├── README.md
│
├── fullstack developer/
│   ├── README.md
│   └── bukti/
│       ├── README.md
│       ├── checkpoint-1/
│       ├── checkpoint-2/
│       └── checkpoint-3-final/
│
├── ai engginer/
│   ├── README.md
│   └── bukti/
│       ├── README.md
│       ├── checkpoint-1/
│       ├── checkpoint-2/
│       └── checkpoint-3-final/
│
└── data scientis/
    ├── README.md
    └── bukti/
        ├── README.md
        ├── checkpoint-1/
        ├── checkpoint-2/
        └── checkpoint-3-final/
```

**Keterangan:**

- `README.md` di direktori utama berisi panduan keseluruhan repositori.
- `README.md` di dalam folder LP menjelaskan kegiatan, ruang lingkup, teknologi atau metode yang benar-benar digunakan, serta tautan ke bukti LP tersebut.
- `bukti/` merupakan lokasi utama untuk menyimpan berkas pendukung kegiatan LP.
- `checkpoint-1/`, `checkpoint-2/`, dan `checkpoint-3-final/` merupakan pengelompokan bukti berdasarkan periode atau checkpoint. Nama folder dapat disesuaikan dengan pembagian checkpoint resmi yang digunakan.

Nama direktori yang tercantum di atas mengikuti nama folder yang sudah ada pada repositori saat dokumentasi ini disusun. Karena itu, penulisan tautan dan lokasi berkas harus mengikuti nama folder tersebut sampai ada perubahan struktur yang disepakati.

## 4. Pemetaan LP dan Lokasi Bukti

Bagian ini merupakan indeks lokasi bukti untuk setiap Learning Path.

| Learning Path | Dokumentasi LP | Lokasi utama bukti |
|---|---|---|
| Fullstack Developer | [`fullstack developer/README.md`](fullstack%20developer/README.md) | [`fullstack developer/bukti/`](fullstack%20developer/bukti/) |
| AI Engineer | [`ai engginer/README.md`](ai%20engginer/README.md) | [`ai engginer/bukti/`](ai%20engginer/bukti/) |
| Data Scientist | [`data scientis/README.md`](data%20scientis/README.md) | [`data scientis/bukti/`](data%20scientis/bukti/) |

### 4.1 Fullstack Developer

**Lokasi bukti:** `fullstack developer/bukti/`

Bukti yang dapat disimpan sesuai aktivitas yang benar-benar dilakukan:

- Tangkapan layar rancangan antarmuka dan hasil implementasi aplikasi.
- Tangkapan layar fitur utama yang sudah berjalan.
- Bukti pengujian API atau integrasi layanan.
- Diagram arsitektur, alur sistem, atau rancangan basis data.
- Bukti pengujian aplikasi dan hasil perbaikannya.
- Bukti penerapan aplikasi, seperti halaman aplikasi yang sudah aktif atau tampilan layanan penyedia hosting.
- Dokumentasi konfigurasi penerapan yang sudah disamarkan apabila memuat informasi sensitif.
- Tautan repositori, aplikasi, atau dokumentasi pendukung.

### 4.2 AI Engineer

**Lokasi bukti:** `ai engginer/bukti/`

Bukti yang dapat disimpan sesuai aktivitas yang benar-benar dilakukan:

- Dokumentasi permasalahan dan tujuan solusi berbasis AI.
- Diagram alur pemrosesan atau rancangan integrasi model.
- Contoh masukan dan keluaran yang aman untuk dipublikasikan.
- Tangkapan layar eksperimen dan implementasi.
- Hasil pengujian, evaluasi, atau perbandingan keluaran.
- Dokumentasi integrasi AI dengan aplikasi atau layanan lain.
- Catatan kendala, perbaikan, dan hasil evaluasi.
- Tautan kode sumber atau demonstrasi, jika tersedia.

### 4.3 Data Scientist

**Lokasi bukti:** `data scientis/bukti/`

Bukti yang dapat disimpan sesuai aktivitas yang benar-benar dilakukan:

- Keterangan sumber dan karakteristik data.
- Dokumentasi proses pengumpulan dan pembersihan data.
- Notebook atau kode pengolahan data.
- Hasil eksplorasi, statistik, dan visualisasi.
- Dokumentasi pemilihan metode analisis atau pemodelan.
- Hasil pengujian serta evaluasi model, jika ada.
- Ringkasan temuan dan interpretasi hasil.
- Tautan laporan atau hasil pekerjaan pendukung.

## 5. Ruang Lingkup Setiap LP

### 5.1 Fullstack Developer

Fokus pada pembangunan aplikasi secara menyeluruh. Ruang lingkupnya dapat meliputi:

- Perancangan antarmuka dan pengalaman pengguna.
- Pengembangan halaman, komponen, dan navigasi aplikasi.
- Pengembangan layanan sisi peladen dan antarmuka pemrograman aplikasi.
- Perancangan serta pengelolaan basis data.
- Autentikasi, otorisasi, dan validasi data.
- Integrasi antarkomponen dan layanan eksternal.
- Pengujian fungsional dan integrasi.
- Penerapan aplikasi pada lingkungan produksi serta pemeriksaan setelah penerapan.

### 5.2 AI Engineer

Fokus pada pembuatan atau penerapan sistem yang memanfaatkan kecerdasan buatan. Ruang lingkupnya dapat meliputi:

- Identifikasi permasalahan yang sesuai untuk diselesaikan dengan AI.
- Penentuan pendekatan dan model yang digunakan.
- Penyiapan serta validasi masukan.
- Integrasi model atau layanan AI.
- Pengembangan alur pemrosesan dan penanganan keluaran.
- Pengujian kualitas, ketepatan, dan konsistensi keluaran.
- Evaluasi keterbatasan, risiko, dan kebutuhan penyempurnaan.

### 5.3 Data Scientist

Fokus pada pengubahan data menjadi informasi yang dapat dipahami dan digunakan. Ruang lingkupnya dapat meliputi:

- Identifikasi kebutuhan analisis dan sumber data.
- Pengumpulan serta pemeriksaan kualitas data.
- Pembersihan dan transformasi data.
- Eksplorasi data dan analisis statistik.
- Visualisasi serta interpretasi hasil.
- Pemilihan dan penerapan metode pemodelan jika diperlukan.
- Evaluasi hasil dan penyusunan kesimpulan berdasarkan data.

## 6. Standar Penyimpanan Bukti

Setiap bukti harus ditempatkan di folder LP yang sesuai dan, apabila memungkinkan, dikelompokkan berdasarkan checkpoint atau periode aktivitas.

Contoh:

```text
fullstack developer/bukti/checkpoint-3-final/
├── 01-ringkasan-aktivitas.png
├── 02-frontend-production.png
├── 03-backend-production.png
├── 04-database-production.png
├── 05-pengujian-api.png
├── 06-pengujian-aplikasi.png
└── tautan-pendukung.md
```

Contoh di atas hanya pola penamaan dan pengelompokan. Masukkan hanya bukti yang benar-benar tersedia dan relevan; jangan membuat berkas seolah-olah suatu aktivitas telah dilakukan.

### Jenis berkas yang dapat digunakan

- Gambar: `.png`, `.jpg`, atau `.webp`.
- Dokumen: `.pdf` atau `.md`.
- Rekaman demonstrasi: tautan video atau berkas video dengan ukuran wajar.
- Hasil teknis: `.txt`, `.json`, atau format lain yang relevan dan aman dibagikan.
- Kode dan notebook: disimpan bersama proyek atau pada lokasi yang dijelaskan dalam README LP.

### Ketentuan bukti

1. Bukti harus berkaitan langsung dengan aktivitas yang dilaporkan.
2. Tangkapan layar harus terbaca dan memperlihatkan konteks yang diperlukan.
3. Bukti pengujian sebaiknya memperlihatkan skenario serta hasilnya.
4. Bukti penerapan harus menunjukkan lingkungan atau aplikasi yang benar-benar digunakan.
5. Jika bukti berupa tautan eksternal, cantumkan tautan dan keterangan singkat pada `tautan-pendukung.md`.
6. Hindari menyimpan tangkapan layar duplikat atau berkas yang tidak berhubungan dengan checkpoint.
7. Pastikan bukti tidak menampilkan kredensial, token, kata sandi, data pribadi, atau informasi rahasia.

## 7. Penamaan Berkas Bukti

Gunakan nama berkas yang konsisten, deskriptif, dan mudah dicari.

Pola yang disarankan:

```text
nomor-urutan_deskripsi-bukti.format
```

Contoh:

```text
01_rancangan-antarmuka.png
02_implementasi-halaman-utama.png
03_pengujian-endpoint-api.png
04_konfigurasi-deployment.png
05_hasil-pengujian-produksi.png
```

Hindari nama umum seperti `image1.png`, `screenshot-baru.png`, atau `final-fix-terbaru2.png` karena tidak menjelaskan isi bukti.

## 8. Dokumentasi Setiap LP

Setiap folder LP wajib memiliki `README.md` yang sekurang-kurangnya menjelaskan:

1. Nama Learning Path.
2. Deskripsi dan tujuan pengerjaan.
3. Ruang lingkup aktivitas.
4. Teknologi, alat, atau metode yang benar-benar digunakan.
5. Struktur folder proyek.
6. Cara menjalankan atau memeriksa hasil pekerjaan, jika relevan.
7. Hasil yang telah dicapai.
8. Kendala dan catatan pengembangan.
9. Lokasi bukti kegiatan.
10. Tautan ke bukti atau hasil demonstrasi, jika tersedia.

Lokasi bukti harus ditulis secara eksplisit pada README masing-masing LP. Dengan demikian, peninjau tidak perlu menebak folder tempat bukti disimpan.

## 9. Alur Pengerjaan dan Pelaporan

Alur umum yang disarankan untuk setiap LP:

1. Memahami instruksi, target, dan kriteria checkpoint.
2. Menentukan pekerjaan yang perlu diselesaikan.
3. Melaksanakan aktivitas sesuai ruang lingkup LP.
4. Menyimpan hasil kerja dan mencatat perubahan penting.
5. Melakukan pengujian atau pemeriksaan sesuai jenis pekerjaan.
6. Mengambil bukti yang relevan pada saat aktivitas dilakukan.
7. Menyimpan bukti ke folder checkpoint yang sesuai.
8. Memperbarui README LP dengan ringkasan aktivitas dan lokasi bukti.
9. Memeriksa kembali kelengkapan dokumentasi sebelum pengumpulan.

Deskripsi aktivitas pada formulir checkpoint harus konsisten dengan pekerjaan dan bukti di repositori. Jangan mencantumkan pekerjaan yang belum dilakukan atau hasil yang belum diverifikasi.

## 10. Pengelolaan Git dan GitHub

Git dan GitHub digunakan untuk menyimpan kode sumber, mengelola riwayat perubahan, dan mendukung kolaborasi.

Praktik yang disarankan:

- Gunakan pesan perubahan yang jelas dan menggambarkan isi perubahan.
- Pisahkan perubahan berdasarkan fitur, perbaikan, atau dokumentasi jika memungkinkan.
- Periksa perubahan sebelum melakukan penyimpanan ke repositori.
- Pastikan berkas bukti ditempatkan di folder yang benar.
- Periksa kembali daftar berkas sebelum melakukan pengiriman perubahan.
- Jangan memasukkan berkas sementara, hasil pembangunan yang tidak diperlukan, atau kredensial.

Contoh pesan perubahan:

```text
feat: menambahkan fitur aplikasi
fix: memperbaiki validasi masukan
test: menambahkan pengujian fitur
docs: memperbarui dokumentasi dan lokasi bukti
```

## 11. Keamanan dan Kerahasiaan

Repositori dapat berisi kode dan bukti aktivitas. Oleh karena itu, setiap berkas harus diperiksa sebelum dipublikasikan.

Jangan mengunggah:

- Kata sandi dan kunci API.
- Token akses atau token bot.
- Berkas `.env` yang berisi nilai rahasia.
- String koneksi basis data yang memuat kredensial.
- Data pribadi atau data pelanggan yang tidak mendapat izin untuk dipublikasikan.
- Tangkapan layar dasbor yang memperlihatkan informasi sensitif.

Jika diperlukan untuk dokumentasi, gunakan contoh konfigurasi dengan nilai samaran dan sensor bagian sensitif pada tangkapan layar.

## 12. Daftar Periksa Sebelum Pengumpulan

Gunakan daftar berikut sebelum mengirimkan hasil checkpoint:

- [ ] README utama sudah menjelaskan struktur repositori.
- [ ] README pada LP yang dikerjakan sudah diperbarui.
- [ ] Deskripsi aktivitas sesuai dengan pekerjaan sebenarnya.
- [ ] Bukti sudah disimpan pada folder LP yang tepat.
- [ ] Bukti sudah dikelompokkan berdasarkan checkpoint.
- [ ] Nama berkas mudah dipahami.
- [ ] Tautan bukti dapat dibuka.
- [ ] Bukti dapat dibaca dan menunjukkan konteks yang cukup.
- [ ] Tidak ada kredensial atau informasi rahasia yang ikut terunggah.
- [ ] Kode atau hasil pekerjaan yang dirujuk dalam dokumentasi tersedia.
- [ ] Perubahan repositori sudah diperiksa sebelum dikirim.

## 13. Penutup

Repositori ini menjadi pusat dokumentasi dan bukti pengerjaan untuk tiga Learning Path: Fullstack Developer, AI Engineer, dan Data Scientist. Pemisahan direktori, README pada setiap LP, serta folder bukti per checkpoint dibuat agar aktivitas dan hasil pekerjaan mudah ditelusuri serta diverifikasi.

Setiap anggota atau pengembang diharapkan menjaga dokumentasi tetap sesuai dengan kondisi pekerjaan sebenarnya, menyimpan bukti pada lokasi yang telah ditentukan, dan memperbarui informasi ketika terdapat perubahan.

Dengan pengelolaan yang konsisten, repositori ini dapat berfungsi sebagai dokumentasi proses, kumpulan hasil pengerjaan, serta rekam jejak pengembangan selama kegiatan capstone.

---

**Repositori:** [Dapoer-Cia/capstone](https://github.com/Dapoer-Cia/capstone)
