# Malevolent Mawar: proyek APK (Capacitor)

Game ada di `www/index.html` (font Barlow Condensed sudah lokal di `www/fonts`, jadi jalan offline).

## Build dengan Android Studio
1. Pasang Node.js 18+, JDK 17+, Android Studio.
2. `npm install`
3. `npx cap sync android` lalu `npx cap open android`
4. Build > Build Bundle(s) / APK(s) > Build APK(s)
   Hasil: `android/app/build/outputs/apk/debug/app-debug.apk`

## Build lewat terminal (tanpa membuka Android Studio)
`npm install && npm run apk` (butuh Android SDK, variabel ANDROID_HOME).

## Build tanpa memasang apa pun
Unggah folder ini ke repo GitHub, buka tab Actions > "Build APK" > Run workflow,
lalu unduh artefak `malevolent-mawar-apk`.

## Setelah mengubah game
Edit `www/index.html`, jalankan `npx cap sync android`, lalu build ulang.

## Ganti identitas aplikasi
- ID paket: `appId` di `capacitor.config.json` DAN `applicationId` + `namespace`
  di `android/app/build.gradle` (dan folder `java/...` bila ingin konsisten).
  Untuk Play Store, wajib ID unik milik Anda.
- Nama: `android/app/src/main/res/values/strings.xml`.
- Ikon: Android Studio > New > Image Asset.
