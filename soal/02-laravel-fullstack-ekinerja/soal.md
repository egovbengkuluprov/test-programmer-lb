# TECHNICAL ASSESSMENT
## Laravel Fullstack Developer
### Studi Kasus: E-Kinerja ASN (Pengelolaan Aktivitas dan Kinerja Pegawai)

**Durasi pengerjaan:** 240 menit (4 jam)  
**Teknologi utama:** PHP, Laravel, MySQL  
**Metode:** Project-Based Technical Assessment

---

## 1. Latar Belakang

Pemerintah daerah membutuhkan sistem informasi untuk membantu pegawai dalam mengelola dan melaporkan aktivitas pekerjaan sehari-hari.

Dalam pelaksanaannya, setiap pegawai memiliki target kinerja yang harus dicapai dalam periode tertentu. Aktivitas pekerjaan yang dilakukan perlu dicatat dan dapat diperiksa oleh atasan sebagai bagian dari proses pemantauan kinerja.

Untuk mendukung kebutuhan tersebut, dibutuhkan aplikasi web sederhana bernama **E-Kinerja ASN**.

Aplikasi ini diharapkan dapat membantu pegawai mencatat aktivitas, menghubungkan aktivitas dengan target kinerja, serta memberikan fasilitas verifikasi oleh atasan.

Anda diminta mengembangkan prototipe aplikasi menggunakan Laravel.

## 2. Tujuan Pengerjaan

Melalui studi kasus ini, peserta diharapkan mampu:

1. Memahami kebutuhan dan alur proses bisnis sederhana.
2. Merancang struktur data dan relasi database.
3. Mengembangkan aplikasi menggunakan Laravel.
4. Membuat antarmuka yang mudah digunakan.
5. Mengimplementasikan alur pencatatan dan verifikasi aktivitas.
6. Menerapkan validasi dan penanganan kondisi tertentu.

## 3. Gambaran Permasalahan

Terdapat dua jenis pengguna dalam aplikasi:

**Pegawai**

Pegawai dapat:

- Melihat daftar target kinerja.
- Mencatat aktivitas pekerjaan.
- Menghubungkan aktivitas dengan target.
- Melihat daftar aktivitas yang telah dicatat.
- Mengetahui status verifikasi aktivitas.

**Atasan**

Atasan dapat:

- Melihat daftar aktivitas pegawai.
- Memeriksa informasi aktivitas.
- Menyetujui aktivitas.
- Menolak aktivitas dengan memberikan catatan.

Untuk kebutuhan asesmen, mekanisme pengguna dapat disederhanakan. Peserta boleh menggunakan mekanisme simulasi pergantian peran atau autentikasi sederhana.

## 4. Kebutuhan Fungsional

### 4.1. Pengelolaan Target Kinerja

Aplikasi dapat menampilkan dan mengelola target kinerja pegawai.

Informasi minimal:

| Field | Keterangan |
|---|---|
| Nama Target | Nama atau uraian target |
| Periode | Periode target |
| Target Kuantitas | Jumlah yang ingin dicapai |
| Satuan | Satuan target |
| Pegawai | Pemilik target |

Contoh target:

| Target | Kuantitas | Satuan |
|---|---:|---|
| Pengembangan aplikasi layanan | 2 | Aplikasi |
| Pemeliharaan sistem informasi | 12 | Kegiatan |
| Penyusunan dokumentasi teknis | 5 | Dokumen |

### 4.2. Pencatatan Aktivitas Harian

Pegawai dapat mencatat aktivitas pekerjaan yang telah dilakukan.

Informasi minimal:

| Field | Keterangan |
|---|---|
| Tanggal | Tanggal aktivitas |
| Target Kinerja | Target yang berkaitan |
| Uraian Aktivitas | Penjelasan pekerjaan |
| Hasil Pekerjaan | Hasil atau output |
| Volume | Jumlah hasil pekerjaan |
| Satuan | Satuan hasil |

Contoh:

- Tanggal: 20 Desember 2026.
- Target: Pengembangan aplikasi layanan.
- Aktivitas: Implementasi modul autentikasi.
- Hasil: Modul autentikasi berhasil dibuat.
- Volume: 1.
- Satuan: Modul.

### 4.3. Daftar dan Status Aktivitas

Aplikasi dapat menampilkan daftar aktivitas yang telah dicatat oleh pegawai.

Setiap aktivitas memiliki status:

| Status | Keterangan |
|---|---|
| Menunggu Verifikasi | Aktivitas belum diperiksa atasan |
| Disetujui | Aktivitas telah disetujui |
| Ditolak | Aktivitas ditolak dan membutuhkan perbaikan |

Pegawai dapat melihat status dan catatan dari atasan.

### 4.4. Verifikasi Aktivitas oleh Atasan

Atasan dapat memeriksa aktivitas yang diajukan pegawai.

Fitur minimal:

- Melihat daftar aktivitas yang menunggu verifikasi.
- Melihat detail aktivitas.
- Menyetujui aktivitas.
- Menolak aktivitas.
- Memberikan catatan ketika aktivitas ditolak.

Pastikan perubahan status dapat tersimpan dan ditampilkan kembali.

## 5. Kebutuhan Antarmuka

Buat antarmuka sederhana yang memudahkan pengguna memahami fungsi aplikasi.

Minimal terdapat halaman:

1. Dashboard.
2. Daftar target kinerja.
3. Form pencatatan aktivitas.
4. Daftar aktivitas pegawai.
5. Halaman verifikasi atasan.

Peserta bebas menentukan desain, tata letak, navigasi, dan komponen antarmuka.

Utamakan kemudahan penggunaan dan kejelasan informasi.

## 6. Kebutuhan Teknis

Teknologi utama:

- PHP.
- Laravel.
- MySQL atau MariaDB.
- HTML.
- CSS.
- JavaScript.

Peserta diperbolehkan menggunakan:

- Laravel Blade.
- Bootstrap atau Tailwind CSS.
- Alpine.js.
- Vue.js.
- Library pendukung lainnya.

Penggunaan Vue.js atau framework frontend lainnya tidak diwajibkan.

Peserta dapat menggunakan Laravel Blade dan JavaScript sederhana untuk menyelesaikan studi kasus.

## 7. Skenario dan Kondisi yang Perlu Diperhatikan

Pastikan aplikasi dapat menangani kondisi berikut:

1. Pegawai belum memiliki target kinerja.
2. Pegawai mencatat aktivitas tanpa memilih target.
3. Aktivitas menunggu verifikasi.
4. Atasan menyetujui aktivitas.
5. Atasan menolak aktivitas dan memberikan catatan.
6. Pegawai melihat hasil verifikasi.
7. Aktivitas yang sudah disetujui tidak boleh diubah sembarangan.

Peserta bebas menentukan mekanisme penanganan kondisi tersebut selama logika aplikasi jelas dan dapat dijelaskan.

## 8. Hasil Pekerjaan yang Diharapkan

Hasil akhir berupa aplikasi web yang sekurang-kurangnya dapat:

- Menampilkan target kinerja.
- Mencatat aktivitas pekerjaan.
- Menghubungkan aktivitas dengan target.
- Menampilkan status aktivitas.
- Melakukan verifikasi oleh atasan.

Peserta wajib menyertakan:

1. Source code aplikasi.
2. Database migration.
3. Seeder atau data contoh.
4. README.md berisi petunjuk instalasi dan penggunaan.
5. AI_USAGE.md apabila menggunakan AI.
6. Screenshot hasil implementasi apabila diperlukan.

## 9. Batasan Pengerjaan

Peserta tidak diwajibkan membangun:

- Sistem penilaian kinerja ASN secara lengkap.
- Perhitungan angka kredit.
- Integrasi dengan aplikasi kepegawaian.
- Integrasi tanda tangan elektronik.
- Multi-level approval.
- Integrasi SSO pemerintah.
- Sistem autentikasi dan otorisasi yang kompleks.
- Laporan kinerja tahunan yang lengkap.

Fokus utama adalah alur pencatatan aktivitas dan verifikasi oleh atasan.

## 10. Kebebasan Solusi

Peserta bebas menentukan:

- Desain database.
- Struktur aplikasi.
- Pendekatan implementasi frontend.
- Mekanisme pergantian peran pengguna.
- Alur verifikasi.
- Bentuk dashboard dan tampilan informasi.

Peserta tidak diwajibkan menggunakan satu desain atau struktur aplikasi tertentu.

Setiap keputusan teknis harus dapat dijelaskan berdasarkan kebutuhan sistem.

## 11. Penggunaan AI

Penggunaan AI diperbolehkan selama pengerjaan.

Peserta dapat menggunakan AI untuk membantu analisis, perancangan, penulisan kode, debugging, dan dokumentasi.

Peserta wajib:

1. Mencantumkan penggunaan AI dalam `AI_USAGE.md`.
2. Memahami kode yang dihasilkan.
3. Mampu menjelaskan alur pencatatan dan verifikasi.
4. Mampu melakukan perubahan sederhana apabila diminta tim penilai.

Penggunaan AI tidak mengurangi nilai selama peserta mampu mempertanggungjawabkan hasil pekerjaan.

## 12. Pengumpulan

Kumpulkan hasil pengerjaan melalui repository GitHub sesuai petunjuk pada README utama.

Pastikan repository dapat diakses oleh tim penilai dan memiliki instruksi untuk menjalankan aplikasi.

**Selamat mengerjakan!**
