# TECHNICAL ASSESSMENT
## Laravel Fullstack Developer
### Studi Kasus: E-TPP ASN (Simulasi Tambahan Penghasilan Pegawai)

**Durasi pengerjaan:** 240 menit (4 jam)  
**Teknologi utama:** PHP, Laravel, MySQL  
**Metode:** Project-Based Technical Assessment

---

## 1. Latar Belakang

Pemerintah daerah membutuhkan sistem untuk membantu pengelolaan dan simulasi perhitungan Tambahan Penghasilan Pegawai (TPP) bagi Aparatur Sipil Negara (ASN).

Dalam prosesnya, perhitungan TPP dapat melibatkan beberapa komponen, seperti nilai dasar TPP, tingkat kehadiran, dan capaian kinerja pegawai.

Untuk mendukung proses tersebut, dibutuhkan aplikasi sederhana yang dapat mengelola data pegawai, mengatur parameter perhitungan, serta menghasilkan simulasi nilai TPP berdasarkan komponen yang telah ditentukan.

Anda diminta mengembangkan sebuah aplikasi web sederhana bernama **E-TPP ASN** menggunakan Laravel.

Aplikasi ini merupakan prototipe untuk kebutuhan simulasi dan bukan sistem penetapan pembayaran TPP resmi.

## 2. Tujuan Pengerjaan

Melalui studi kasus ini, peserta diharapkan mampu:

1. Mengembangkan aplikasi web menggunakan Laravel.
2. Merancang dan mengelola struktur database.
3. Mengimplementasikan logika bisnis dalam proses perhitungan.
4. Membuat antarmuka sederhana untuk pengelolaan data.
5. Menerapkan validasi dan penanganan kesalahan.
6. Menjelaskan keputusan teknis yang digunakan.

## 3. Gambaran Permasalahan

Aplikasi harus dapat membantu administrator melakukan simulasi perhitungan TPP pegawai berdasarkan data dan parameter yang tersedia.

Untuk menyederhanakan studi kasus, gunakan ketentuan simulasi berikut.

### 3.1. Komponen Perhitungan

Nilai dasar TPP ditentukan sebesar **Rp5.000.000**.

Komponen perhitungan terdiri dari:

| Komponen | Bobot |
|---|---:|
| Kehadiran | 40% |
| Kinerja | 60% |
| Total | 100% |

Contoh:

- Nilai dasar TPP: Rp5.000.000.
- Persentase kehadiran: 90%.
- Persentase kinerja: 80%.

Rumus simulasi:

Nilai kehadiran:

`Nilai Dasar TPP × 40% × Persentase Kehadiran`

Nilai kinerja:

`Nilai Dasar TPP × 60% × Persentase Kinerja`

Total TPP simulasi:

`Nilai Kehadiran + Nilai Kinerja`

Contoh hasil:

- Komponen kehadiran: Rp1.800.000.
- Komponen kinerja: Rp2.400.000.
- Total simulasi TPP: Rp4.200.000.

Peserta diperbolehkan mengembangkan pendekatan perhitungan lain, selama tetap sesuai dengan parameter dan kebutuhan simulasi yang diberikan serta dapat menjelaskan alasannya.

## 4. Kebutuhan Fungsional

Buat aplikasi dengan fitur utama berikut.

### 4.1. Pengelolaan Data Pegawai

Aplikasi dapat melakukan:

- Menampilkan daftar pegawai.
- Menambahkan data pegawai.
- Mengubah data pegawai.
- Menghapus data pegawai.

Data minimal pegawai:

| Field | Keterangan |
|---|---|
| NIP | Nomor induk pegawai |
| Nama | Nama pegawai |
| Unit Kerja | Nama unit kerja |
| Jabatan | Jabatan pegawai |

Peserta bebas menentukan struktur tabel dan relasi yang digunakan.

### 4.2. Pengelolaan Parameter TPP

Aplikasi menyediakan pengaturan parameter simulasi berupa:

- Nilai dasar TPP.
- Bobot kehadiran.
- Bobot kinerja.

Ketentuan:

- Bobot komponen harus memiliki nilai yang valid.
- Total bobot kehadiran dan kinerja harus 100%.
- Nilai dasar TPP tidak boleh negatif.

### 4.3. Simulasi Perhitungan TPP

Administrator dapat melakukan simulasi perhitungan TPP berdasarkan:

- Pegawai yang dipilih.
- Persentase kehadiran.
- Persentase kinerja.

Aplikasi harus menampilkan:

- Nama pegawai.
- Nilai dasar TPP.
- Persentase kehadiran.
- Persentase kinerja.
- Nilai komponen kehadiran.
- Nilai komponen kinerja.
- Total TPP simulasi.

### 4.4. Riwayat Simulasi

Aplikasi dapat menyimpan dan menampilkan hasil simulasi yang telah dilakukan.

Informasi minimal:

- Pegawai.
- Periode simulasi.
- Nilai kehadiran.
- Nilai kinerja.
- Total hasil simulasi.
- Waktu perhitungan.

Riwayat yang telah disimpan harus dapat ditampilkan kembali tanpa harus melakukan perhitungan ulang.

## 5. Kebutuhan Teknis

Teknologi utama yang digunakan:

- PHP.
- Laravel.
- MySQL atau MariaDB.
- HTML, CSS, dan JavaScript.

Peserta diperbolehkan menggunakan:

- Bootstrap atau Tailwind CSS.
- Laravel Blade.
- Laravel Eloquent ORM.
- Library pendukung lainnya.
- JavaScript framework apabila diperlukan.

Peserta bebas menentukan struktur aplikasi sesuai pendekatan masing-masing.

Tidak diwajibkan menggunakan arsitektur yang kompleks.

## 6. Ketentuan dan Skenario Pengujian

Pastikan aplikasi dapat menangani kondisi berikut:

1. Pegawai dengan persentase kehadiran 100%.
2. Pegawai dengan persentase kehadiran 0%.
3. Persentase kinerja yang berbeda.
4. Bobot kehadiran dan kinerja yang tidak berjumlah 100%.
5. Nilai dasar TPP negatif atau tidak valid.
6. Data pegawai yang belum lengkap.
7. Perhitungan untuk periode yang berbeda.

Peserta tidak harus membuat sistem yang kompleks untuk menangani semua kondisi. Namun, logika validasi dan perilakunya harus dapat dijelaskan.

## 7. Hasil Pekerjaan yang Diharapkan

Hasil akhir berupa aplikasi web yang sekurang-kurangnya dapat:

- Mengelola data pegawai.
- Mengelola parameter simulasi.
- Melakukan perhitungan TPP.
- Menyimpan dan menampilkan riwayat simulasi.

Peserta juga wajib menyertakan:

1. Source code aplikasi.
2. Database migration.
3. Seeder atau data contoh agar aplikasi mudah diuji.
4. README.md berisi petunjuk instalasi dan menjalankan aplikasi.
5. AI_USAGE.md apabila menggunakan AI.
6. Screenshot hasil implementasi apabila diperlukan.

## 8. Batasan Pengerjaan

Dalam waktu empat jam, peserta tidak diwajibkan membangun:

- Sistem payroll atau pembayaran.
- Integrasi dengan aplikasi E-Absensi sungguhan.
- Integrasi dengan aplikasi E-Kinerja sungguhan.
- Multi-level approval.
- Integrasi tanda tangan elektronik.
- Sistem autentikasi dan otorisasi yang kompleks.
- Laporan keuangan atau laporan administrasi lengkap.

Fokus utama adalah implementasi fungsi pengelolaan data, logika perhitungan, dan hasil simulasi.

## 9. Kebebasan Solusi

Tidak ada satu struktur database atau arsitektur yang wajib digunakan.

Peserta bebas menentukan:

- Struktur tabel dan relasi.
- Pemisahan controller, service, dan model.
- Bentuk antarmuka aplikasi.
- Metode penyimpanan hasil simulasi.
- Pendekatan pengujian.

Namun, setiap keputusan teknis harus dapat dijelaskan.

## 10. Penggunaan AI

Penggunaan AI diperbolehkan selama pengerjaan.

Peserta dapat menggunakan AI untuk membantu analisis, perancangan, penulisan kode, debugging, dan dokumentasi.

Peserta wajib:

1. Mencantumkan penggunaan AI dalam `AI_USAGE.md`.
2. Memahami kode yang dihasilkan.
3. Mampu menjelaskan logika perhitungan.
4. Mampu melakukan perubahan sederhana apabila diminta tim penilai.

Penggunaan AI tidak mengurangi nilai selama peserta mampu mempertanggungjawabkan hasil pekerjaan.

## 11. Pengumpulan

Kumpulkan hasil pengerjaan melalui repository GitHub sesuai petunjuk pada README utama.

Pastikan repository dapat diakses oleh tim penilai dan memiliki instruksi untuk menjalankan aplikasi.

**Selamat mengerjakan!**
