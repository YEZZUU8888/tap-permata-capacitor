# Tap Permata — Capacitor (APK Android)

Bungkus game web **Tap Permata — Mini-Game ala Hoseki** jadi APK Android beneran.
Game aslinya dari Space `tap-permata-mini-game-ala-hoseki`, diekspor ke `www/index.html` (37 KB, self-contained).

## Yang sudah disiapin di sini

- `www/index.html` — game Tap Permata (30 detik, permata +5/+10/+15, lumpur −5/−10, diamond + rekor di localStorage, galeri 3 kartu blur)
- `capacitor.config.json` — appId `id.hoseki.tappermata`, appName `Tap Permata`, webDir `www`
- `package.json` — Capacitor 7.4.0 (`@capacitor/core`, `@capacitor/cli`, `@capacitor/android`)
- `.github/workflows/build-apk.yml` — build APK otomatis di GitHub Actions (tanpa PC)

## Kenapa tidak langsung jadi APK di sini

VM Luna tidak punya Java / Android SDK (`java: command not found`), dan Luthfi cuma punya HP.
Jadi APK-nya di-build di cloud, lewat GitHub Actions — gratis untuk repo publik.

## Cara build (tanpa PC)

1. Buat repo GitHub baru, upload semua file di folder ini.
2. Buka tab **Actions** di repo itu, jalankan workflow **Build APK**.
   Workflow akan: install Node 20, `npm ci`, `npx cap add android` (kalau folder `android/` belum ada), `npx cap sync`, lalu `./gradlew assembleDebug`.
3. Download hasil **Artifacts → tap-permata-debug-apk** → file `app-debug.apk`.
4. Install APK itu di HP Android (izinkan "install dari sumber tidak dikenal" untuk file itu).
5. APK debug ini cukup buat dipakai sendiri. Kalau mau naik ke Play Store, butuh:
   - signing key (keystore) + `assembleRelease` + AAB, bukan APK debug
   - akun Google Play ($25 sekali), ikon 512×512, screenshot, deskripsi

## Cara build di PC (kalau ada PC / pinjam PC)

```bash
cd capacitor-tap-permata
npm install
npx cap add android
npx cap sync
npx cap open android   # buka di Android Studio, lalu Run / Build APK
# atau langsung: cd android && ./gradlew assembleDebug
# hasil: android/app/build/outputs/apk/debug/app-debug.apk
```

Butuh: Node 20+, Java 17, Android Studio + SDK 34+.

## Catatan

- Game ini web statis, jadi tidak butuh server. Semua skor/rekor tersimpan di HP (localStorage), sama seperti versi web.
- Font Google (Cinzel + Quicksand) dimuat dari internet — kalau offline, fallback ke font sistem, game tetap jalan.
- Jangan upload keystore / password ke repo. Untuk release, simpan keystore sebagai GitHub Secret.
