# Panduan Video Pertemuan 1 — Jefzy

**Target durasi:** 7–12 menit  
**Judul:** `Pertemuan-1-2024520022-Romeo-Djefzy-Romadhoni`  
**Format:** rekaman layar + wajah (picture-in-picture), minimal 720p. Wajah terlihat minimal 50% durasi.

> Jangan merekam atau memperlihatkan password, Personal Access Token (PAT), kode pemulihan, atau data pribadi sensitif. Gunakan akun dan perangkat milik sendiri.

## Susunan video dan naskah

### 00:00–00:30 — Pembukaan
"Halo, nama saya Romeo Djefzy Romadhoni, biasa dipanggil Jefzy. Saya mahasiswa Teknik Informatika Universitas Islam Madura, angkatan 2024. Pada video ini saya akan menjelaskan persiapan praktikum Pemrograman Berbasis Platform Pertemuan 1, akun GitHub, lingkungan pengembangan, dan pengujian HTTP."

### 00:30–02:15 — Fungsi aplikasi kelompok (sekitar 2 menit)
Bagian ini harus disesuaikan dengan domain aplikasi kelompok yang benar-benar disepakati bersama. Jelaskan:
1. Masalah yang ingin diselesaikan.
2. Siapa pengguna aplikasi.
3. Fitur minimum yang akan dibuat (MVP).
4. Arsitektur: Svelte → REST API → Express → Prisma → MySQL, dan Flutter menggunakan REST API yang sama.

Jangan mengarang nama domain atau fitur kelompok jika belum disepakati.

### 02:15–04:00 — Akun GitHub (sekitar 2 menit)
Tampilkan profil GitHub `https://github.com/mazjeff-dev`, repositori My Profile setelah dibuat, serta proses clone dan push. Jelaskan bahwa GitHub digunakan untuk menyimpan kode dan mencatat kontribusi. Bila modul mewajibkan format username `3digit_NIM_nama_panggilan`, tiga digit terakhir NIM 2024520022 adalah `022`, sehingga format yang perlu dikonfirmasi ke dosen adalah `022_Jefzy`. Username yang saat ini diberikan adalah `mazjeff-dev`; jangan menggantinya sebelum memastikan aturan dosen dan konsekuensi perubahan URL.

### 04:00–08:45 — Instalasi dan verifikasi software (sekitar 5 menit)
Tampilkan terminal dan hasil perintah berikut (jalankan di komputer sendiri):

```bash
git --version
git config --global user.name
git config --global user.email
code --version
code --list-extensions
node -v
npm -v
flutter --version
flutter doctor
flutter devices
```

Standar versi yang dicantumkan modul:
- Git minimal 2.40
- Node.js 24 LTS
- npm minimal 10
- VS Code versi stable terbaru
- Flutter 3.x stable
- Android Studio + Android SDK API 34
- HTTP client: Postman, Insomnia, atau Thunder Client

Tampilkan Android Studio Device Manager dan emulator jika tersedia. Jelaskan status `[✓]`, `[!]`, atau `[✗]` dari `flutter doctor`. Jangan mengklaim berhasil bila belum terverifikasi; jelaskan kendala yang benar-benar muncul.

### 08:45–10:30 — Pengujian HTTP dan penutup (1–3 menit)
Jika lampiran API praktikum sudah tersedia di root repository, jalankan server:

```bash
node lampiran-api-praktikum/src/server.js
```

Di terminal kedua, uji:

```bash
curl -i http://localhost:4000/api/v1
```

Di Postman/Thunder Client, kirim `GET http://localhost:4000/api/v1`. Tampilkan status `200 OK`, body, dan headers. Respons yang diharapkan menurut modul adalah pesan `Welcome to API v1`.

Tutup video:
"Demikian demonstrasi persiapan praktikum Pertemuan 1. Repository My Profile saya dapat diakses melalui tautan yang saya cantumkan pada deskripsi. Terima kasih."

## Checklist sebelum upload

- [ ] Durasi 7–12 menit
- [ ] Resolusi minimal 720p dan audio jelas
- [ ] Wajah terlihat minimal 50% durasi
- [ ] Empat bagian video ditampilkan
- [ ] Output verifikasi software berasal dari komputer sendiri
- [ ] Status HTTP 200 ditampilkan
- [ ] Tidak ada password atau token terlihat
- [ ] Upload sebagai Unlisted (YouTube) atau akses Google Drive dibatasi sesuai instruksi dosen
- [ ] Tambahkan timestamp dan URL repository di deskripsi
