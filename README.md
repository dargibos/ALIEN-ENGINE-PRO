# ALIEN ENGINE PRO (Android APK Project)

Proyek Capacitor siap-build untuk menghasilkan file `.apk` secara otomatis lewat **GitHub Actions**.

## Cara Build APK di GitHub
1. Buat repositori baru di GitHub (atau pakai repo khusus APK) lalu ekstrak & unggah semua isi ZIP ini ke branch `main` (pastikan folder `.github/workflows/build-apk.yml` ikut terunggah).
2. Buka tab **Actions** di repositori GitHub, pilih workflow **Build Android APK**, dan tunggu hingga statusnya hijau (sekitar 2–4 menit).
3. Klik hasil build terbaru, lalu unduh artifact **`ALIEN-ENGINE-PRO-APK`** di bagian bawah untuk mendapatkan file `app-debug.apk` siap install di Android.
