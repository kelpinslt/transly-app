---
name: transly-verify
description: Verifikasi build, tes, privasi, dan perilaku di HP untuk aplikasi Transly sebelum menyatakan fitur atau milestone selesai.
---

# Transly — verifikasi sebelum "selesai"

Laporkan hasil apa adanya, termasuk yang gagal atau tidak bisa dicek.

## 1. Build & tes

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug   # laporkan warning baru saja
```
Perubahan pada `TextFilter`, `TranslationCache`, `TextFitter` harus disertai tes.

## 2. Audit privasi & arsitektur (harus kosong)

```bash
grep -rnE 'Log\.[dviwe]\(.*(\.text|translated|block\.text)' app/src/main --include=*.kt
grep -rnE 'SYSTEM_ALERT_WINDOW|FOREGROUND_SERVICE|POST_NOTIFICATIONS|TYPE_APPLICATION_OVERLAY|QUERY_ALL_PACKAGES' app/src/main
grep -rnE 'Timer\(|scheduleAtFixedRate|while *\(true\)|repeatOnLifecycle|ticker\(' app/src/main/java   # timer/polling saat idle
grep -nE 'hilt|dagger|koin|firebase|crashlytics|analytics' app/build.gradle.kts gradle/libs.versions.toml
```
Manifest: `<uses-permission>` hanya `INTERNET`; `allowBackup="false"`; service dilindungi `android:permission` (`BIND_ACCESSIBILITY_SERVICE`, tile: `BIND_QUICK_SETTINGS_TILE`). Hasil grep yang muncul harus dijelaskan atau diperbaiki (repeatOnLifecycle di UI Activity boleh).

## 3. Di perangkat (jika `adb devices` menunjukkan HP)

```bash
./gradlew :app:installDebug
adb logcat -c && adb logcat -s Transly
```
Cek sesuai milestone di docs/BUILD_GUIDE.md (idle tanpa event, jumlah blok, mode pesawat, posisi overlay, waktu tap→tampil). Jika tidak ada HP tersambung, katakan langkah ini belum dijalankan dan berikan checklist manual.

## 4. Rilis (M5)

```bash
./gradlew :app:assembleRelease && ls -lh app/build/outputs/apk/release/
```
`isMinifyEnabled = true`, `isShrinkResources = true`; bandingkan ukuran dengan baseline M0.

## 5. Laporan

Pakai format laporan akhir di CLAUDE.md (maks 15 baris). Tabel validasi: perintah · lulus / gagal / belum dicek. Jangan menandai lulus untuk langkah yang tidak dijalankan. Jangan merangkum kode.
