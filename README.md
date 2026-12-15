# Pengingat Sholat & Teman Ibadah — Android + GitHub Actions

## Build APK
1. Upload semua isi folder proyek ini ke repository GitHub (jangan upload ZIP sebagai satu file).
2. Buka tab **Actions**.
3. Pilih workflow **Build APK**, lalu tekan **Run workflow**.
4. Setelah selesai, buka run yang hijau → bagian **Artifacts** → unduh `Pengingat-Sholat-APK`.
5. Ekstrak ZIP artifact untuk mendapatkan `app-debug.apk`.

## Izin
Aplikasi meminta izin lokasi saat fitur GPS digunakan. Kompas menggunakan sensor perangkat dan tidak punya izin Android tersendiri. Tidak semua HP memiliki sensor kompas magnetik; jika tidak ada, gunakan derajat/manual.

## Ganti ikon
Di halaman Profil aplikasi ada fitur **Ganti ikon APK**. Fitur tersebut hanya mengekspor gambar PNG 512×512. Android tidak mengizinkan halaman HTML mengganti ikon launcher APK yang sudah terpasang secara langsung. Untuk menerapkan ikon baru, ganti ikon launcher native di proyek Android lalu build ulang APK. Proyek ini memakai ikon launcher bawaan Android sementara.

## Catatan
- Target Android 12 (API 32) untuk menghindari permintaan izin notifikasi runtime yang baru, namun izin lokasi tetap diminta saat dipakai.
- Notifikasi HTML/JavaScript tidak dijamin berjalan ketika aplikasi ditutup atau berada di latar belakang. Pengingat yang andal saat aplikasi ditutup membutuhkan implementasi notifikasi native/WorkManager.
- Jadwal sholat memakai API Aladhan; cocokkan dengan jadwal resmi setempat.
