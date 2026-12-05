# Cara membuat APK Focus Beats

Proyek ini membungkus aplikasi web Focus Beats (folder `www`) menjadi aplikasi Android dengan Capacitor.

## Cara A: tanpa install apa pun di komputer (GitHub Actions)

1. Buat akun GitHub (gratis) lalu buat repository baru, misalnya `focus-beats`.
2. Unggah semua isi folder ini ke repository itu, termasuk folder `.github`
   (di halaman repository: Add file > Upload files, lalu seret semua file).
   Folder `.github` kadang tersembunyi di Windows/Mac; pastikan ikut terunggah.
3. Buka tab **Actions**, pilih workflow **Build APK**, klik **Run workflow**.
4. Tunggu sekitar 5 sampai 10 menit sampai tanda centang hijau.
5. Klik run tersebut, lalu unduh **FocusBeats-apk** di bagian Artifacts. Ekstrak zip-nya; isinya `app-debug.apk`.
6. Kirim `app-debug.apk` ke ponsel, buka, dan izinkan "Install dari sumber tidak dikenal" bila diminta.

## Cara B: build di komputer sendiri

Butuh: Node.js 20+, Java JDK 17, dan Android Studio (untuk Android SDK).

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug        # Windows: gradlew.bat assembleDebug
```

APK ada di `android/app/build/outputs/apk/debug/app-debug.apk`.
Alternatif: `npx cap open android`, lalu di Android Studio pilih Build > Build APK(s).

## Mengubah aplikasi

Edit `www/index.html`, lalu ulangi build (Cara A: unggah ulang file itu dan jalankan workflow lagi).

## Catatan

- Ini APK debug, cukup untuk dipakai pribadi. Untuk Google Play perlu APK/AAB bertanda tangan (signed).
- Suara latar dan timer saat layar terkunci belum tentu stabil di dalam aplikasi pembungkus ini. Jika berhenti saat layar mati, matikan penghemat baterai untuk Focus Beats di pengaturan Android. Kestabilan penuh butuh plugin layanan latar (foreground service) native.
