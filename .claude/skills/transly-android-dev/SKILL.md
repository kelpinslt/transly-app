---
name: transly-android-dev
description: Gunakan saat menulis, mengubah, atau merencanakan kode aplikasi Android Transly (terjemahan EN→ID in-place via AccessibilityService + ML Kit).
---

# Transly — aturan pengembangan

Transly: tap bubble → teks di layar aplikasi mana pun dibaca lewat AccessibilityService → diterjemahkan on-device dengan ML Kit (EN→ID) → ditampilkan di atas teks asli. Target: ringan, hemat baterai, privasi penuh.

## Prinsip yang tidak boleh dilanggar

1. **Kotlin murni, satu modul `:app`.** Tanpa Hilt/Koin/Dagger, tanpa multi-modul, tanpa library overlay/bubble pihak ketiga. Abaikan saran Clean Architecture berlapis atau DI dari skill review lain.
2. **Semua window dibuat oleh AccessibilityService** dengan `TYPE_ACCESSIBILITY_OVERLAY`. Dilarang: `SYSTEM_ALERT_WINDOW`, `OverlayService`, foreground service, notifikasi, `QUERY_ALL_PACKAGES`. `<uses-permission>` hanya `INTERNET`; atribut `android:permission` pada service (`BIND_ACCESSIBILITY_SERVICE`, `BIND_QUICK_SETTINGS_TILE`) wajib. Daftar aplikasi lewat `<queries>` intent MAIN/LAUNCHER.
3. **Idle = tanpa event, tanpa timer.** Saat overlay tidak tampil, `serviceInfo.eventTypes = 0`. Event scroll/window hanya disubscribe saat `Showing`. Dilarang `Timer`, polling, `delay` berulang, atau `Handler.postDelayed` yang berjalan saat idle (pengecualian: satu kali auto-redup bubble setelah disentuh).
4. **Privasi di kode.** Jangan me-log, menyimpan, atau mengirim isi teks layar. Log hanya angka. Lewati node `isPassword`, paket Transly sendiri, dan paket di daftar pengecualian. `android:allowBackup="false"`.
5. **Satu akses jaringan:** unduhan model ML Kit. Tanpa analitik atau crash reporter pihak ketiga.

## Struktur paket (`dev.transly.app`)

```
ui/          MainActivity, SettingsScreen (Compose), SetupState
service/     TranslyAccessibilityService  ← satu-satunya pemegang AccessibilityService
capture/     TextBlock, ScreenReader, TextFilter
translate/   TranslationEngine (ML Kit), TranslationCache (LruCache 500)
overlay/     OverlayController, BubbleView, TranslationOverlayView, TextFitter
tile/        TranslyTileService
data/        Prefs (DataStore)
```

- `capture`, `translate`, `overlay/TextFitter` tidak mengimpor `ui` atau bagian `overlay` lain.
- `TextFilter`, `TranslationCache`, `TextFitter` bebas Android framework (fungsi ukur teks diinjeksi) dan wajib punya unit test JVM.
- Kelas selain service menerima `AccessibilityNodeInfo` / `WindowManager` / `Context` sebagai parameter; jangan simpan referensi service secara statis.

## State machine (OverlayController)

`Idle → Capturing → Translating → Showing → Idle`

- Tap bubble: `Idle → Capturing`. Long-press: tampil selama ditahan (intip), `Idle` saat dilepas.
- Di `Showing`: tap overlay (ditelan), `TYPE_VIEW_SCROLLED`, `TYPE_WINDOW_STATE_CHANGED`, `TYPE_WINDOWS_CHANGED`, back/home → `Idle`.
- Tap bubble saat `Capturing/Translating` membatalkan job yang sedang jalan.
- Gaya teks default: pill semi-opaque (±85%); outline opsional dari Prefs.

## Gaya kode

- Satu `CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)` milik service, dibatalkan di `onDestroy()`/`onUnbind()`. Kerja berat di `Dispatchers.Default`; View hanya di Main.
- ML Kit `Task` → `kotlinx-coroutines-play-services` `await()`.
- Overlay: satu `Canvas` + `StaticLayout`; `Paint`/`TextPaint` dialokasikan sekali, bukan di `onDraw()`.
- Semua versi di `gradle/libs.versions.toml`. Tanya dulu sebelum menambah dependensi.

## Siklus kerja

```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:installDebug
adb logcat -s Transly
```
Setelah install ulang, accessibility service biasanya mati; ingatkan pengguna mengaktifkannya lagi. Di Android 13+ APK sideload perlu "Allow restricted settings" di App info.

## Disiplin kerja

- Hanya kerjakan milestone yang diminta; ide lain → satu baris "Catatan".
- Jangan menebak versi library atau perilaku API; cek dokumentasi resmi/Android CLI, kalau tidak bisa → tanya.
- Ikuti Protokol kerja & format laporan di CLAUDE.md.

Untuk pola Accessibility + overlay + ML Kit, muat skill `android-a11y-overlay`. Sebelum menyatakan selesai, jalankan skill `transly-verify`.
