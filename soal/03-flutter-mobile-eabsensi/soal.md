# TECHNICAL ASSESSMENT
## Flutter Mobile Developer
### Studi Kasus: E-Absensi ASN (Aplikasi Presensi Pegawai)

**Durasi pengerjaan:** 240 menit (4 jam)  
**Teknologi utama:** Flutter dan Dart  
**Metode:** Project-Based Technical Assessment

---

## 1. Latar Belakang

Pemerintah daerah membutuhkan aplikasi mobile yang dapat membantu pegawai melakukan pencatatan kehadiran secara praktis.

Selama ini, pencatatan kehadiran dapat melibatkan proses yang berbeda-beda. Oleh karena itu, diperlukan aplikasi mobile sederhana yang memungkinkan pegawai melakukan presensi masuk dan pulang, serta melihat riwayat kehadiran.

Anda diminta mengembangkan prototipe aplikasi mobile bernama **E-Absensi ASN** menggunakan Flutter.

Aplikasi ini merupakan simulasi aplikasi presensi dan tidak diwajibkan terhubung dengan server kepegawaian sungguhan.

## 2. Tujuan Pengerjaan

Melalui studi kasus ini, peserta diharapkan mampu:

1. Mengembangkan aplikasi mobile menggunakan Flutter dan Dart.
2. Membuat antarmuka aplikasi yang mudah digunakan.
3. Mengelola state aplikasi.
4. Mengelola dan menampilkan data presensi.
5. Menangani kondisi kesalahan atau data yang tidak valid.
6. Menjelaskan struktur dan pendekatan teknis yang digunakan.

## 3. Gambaran Permasalahan

Seorang pegawai menggunakan aplikasi E-Absensi ASN untuk melakukan presensi harian.

Ketika membuka aplikasi, pegawai dapat melihat profil dan status kehadiran hari ini.

Pegawai dapat melakukan presensi masuk ketika belum melakukan presensi pada hari tersebut.

Setelah melakukan presensi masuk, pegawai dapat melakukan presensi pulang.

Aplikasi juga menyediakan riwayat presensi agar pegawai dapat melihat catatan kehadirannya.

## 4. Kebutuhan Fungsional

### 4.1. Halaman Dashboard

Buat halaman utama yang menampilkan:

- Nama pegawai.
- NIP.
- Unit kerja.
- Tanggal hari ini.
- Status presensi hari ini.
- Jam presensi masuk.
- Jam presensi pulang.

Desain dashboard bebas, tetapi informasi harus mudah dibaca.

### 4.2. Presensi Masuk

Pegawai dapat melakukan presensi masuk melalui aplikasi.

Ketentuan:

1. Pegawai dapat melakukan presensi masuk apabila belum memiliki catatan presensi masuk pada hari tersebut.
2. Aplikasi menyimpan waktu presensi masuk.
3. Setelah berhasil, status presensi diperbarui.
4. Tombol presensi masuk tidak dapat digunakan kembali setelah presensi berhasil dilakukan.

### 4.3. Presensi Pulang

Pegawai dapat melakukan presensi pulang setelah melakukan presensi masuk.

Ketentuan:

1. Presensi pulang hanya dapat dilakukan apabila pegawai sudah melakukan presensi masuk.
2. Aplikasi menyimpan waktu presensi pulang.
3. Setelah berhasil, status presensi diperbarui.
4. Pegawai tidak dapat melakukan presensi pulang berulang kali.

### 4.4. Riwayat Presensi

Buat halaman riwayat presensi yang menampilkan catatan kehadiran pegawai.

Informasi minimal:

| Informasi | Keterangan |
|---|---|
| Tanggal | Tanggal presensi |
| Jam Masuk | Waktu presensi masuk |
| Jam Pulang | Waktu presensi pulang |
| Status | Status kehadiran |

Peserta dapat menggunakan beberapa data simulasi sebagai riwayat awal.

### 4.5. Profil Pegawai

Sediakan informasi profil sederhana yang menampilkan:

- Nama.
- NIP.
- Jabatan.
- Unit kerja.

Data dapat berasal dari mock data atau penyimpanan lokal.

## 5. Kebutuhan Antarmuka

Minimal terdapat halaman berikut:

1. Dashboard.
2. Presensi.
3. Riwayat presensi.
4. Profil pegawai.

Peserta bebas menentukan navigasi aplikasi, desain visual, warna, ikon, dan komponen UI.

Utamakan tampilan yang konsisten, sederhana, dan mudah digunakan.

## 6. Kebutuhan Teknis

Teknologi utama:

- Flutter.
- Dart.

Peserta diperbolehkan menggunakan:

- Material Design.
- Provider, BLoC/Cubit, Riverpod, atau pendekatan state management lainnya.
- SharedPreferences atau Hive untuk penyimpanan lokal.
- Dio atau HTTP untuk komunikasi API.
- Library pendukung lainnya.

Penggunaan BLoC/Cubit menjadi nilai tambah, tetapi peserta tetap diperbolehkan memilih pendekatan state management yang dikuasai selama dapat menjelaskan alasan pemilihannya.

Aplikasi boleh menggunakan mock data atau penyimpanan lokal. Integrasi backend sungguhan tidak diwajibkan.

## 7. Skenario dan Kondisi yang Perlu Diperhatikan

Pastikan aplikasi menangani kondisi berikut:

1. Pegawai belum melakukan presensi masuk.
2. Pegawai sudah melakukan presensi masuk.
3. Pegawai sudah melakukan presensi pulang.
4. Pegawai mencoba melakukan presensi masuk berulang.
5. Pegawai mencoba melakukan presensi pulang sebelum presensi masuk.
6. Riwayat presensi masih kosong.
7. Terjadi kesalahan ketika menyimpan data presensi.

Peserta bebas menentukan mekanisme penanganan kondisi tersebut selama perilaku aplikasi konsisten dan dapat dijelaskan.

## 8. Hasil Pekerjaan yang Diharapkan

Hasil akhir berupa aplikasi Flutter yang sekurang-kurangnya dapat:

- Menampilkan dashboard dan profil pegawai.
- Melakukan presensi masuk.
- Melakukan presensi pulang.
- Menampilkan riwayat presensi.
- Menangani kondisi presensi yang tidak valid.

Peserta wajib menyertakan:

1. Source code Flutter.
2. README.md berisi petunjuk instalasi dan menjalankan aplikasi.
3. Penjelasan pendekatan state management.
4. AI_USAGE.md apabila menggunakan AI.
5. Screenshot hasil implementasi apabila diperlukan.

Aplikasi harus dapat dijalankan pada emulator atau perangkat Android.

Tidak diwajibkan mengunggah aplikasi ke Play Store atau App Store.

## 9. Batasan Pengerjaan

Dalam waktu empat jam, peserta tidak diwajibkan membangun:

- Integrasi GPS dan geofencing.
- Face recognition.
- Liveness detection.
- Push notification.
- Integrasi server produksi.
- Sistem autentikasi kompleks.
- Integrasi SSO pemerintah.
- Sistem persetujuan atasan.
- Publikasi ke Play Store atau App Store.

Fokus utama adalah fungsi presensi, pengelolaan state, konsistensi data, dan kualitas antarmuka aplikasi.

## 10. Kebebasan Solusi

Peserta bebas menentukan:

- Struktur folder aplikasi.
- State management.
- Desain antarmuka.
- Penyimpanan data.
- Penggunaan mock data atau API.
- Library pendukung.

Tidak ada satu pendekatan teknis yang diwajibkan selain penggunaan Flutter dan Dart sebagai teknologi utama.

Setiap keputusan teknis harus dapat dijelaskan dan dipertanggungjawabkan.

## 11. Penggunaan AI

Penggunaan AI diperbolehkan selama pengerjaan.

Peserta dapat menggunakan AI untuk membantu analisis, perancangan UI, penulisan kode, debugging, dan dokumentasi.

Peserta wajib:

1. Mencantumkan penggunaan AI dalam `AI_USAGE.md`.
2. Memahami kode yang dihasilkan.
3. Mampu menjelaskan alur presensi dan pengelolaan state.
4. Mampu melakukan perubahan sederhana apabila diminta tim penilai.

Penggunaan AI tidak mengurangi nilai selama peserta mampu mempertanggungjawabkan hasil pekerjaan.

## 12. Pengumpulan

Kumpulkan hasil pengerjaan melalui repository GitHub sesuai petunjuk pada README utama.

Pastikan repository dapat diakses oleh tim penilai dan memiliki instruksi untuk menjalankan aplikasi.

**Selamat mengerjakan!**
