# Transly — Panduan Build dengan Claude Code

Satu milestone = satu sesi Claude Code = satu commit. Tempel prompt milestone apa adanya, biarkan Claude Code bekerja, lalu cek checklist-nya di HP.

## Aturan kerja

1. Mulai setiap milestone dengan `/clear` agar konteks bersih. CLAUDE.md dan skill otomatis dibaca lagi.
2. Untuk M0 dan M4 (yang paling besar), tekan **Shift+Tab** sampai masuk *plan mode*, setujui rencananya, baru biarkan menulis kode. Setelah setuju cukup jawab "lanjut".
3. Build gagal → `Gunakan subagent android-build-fixer.`
4. Sebelum commit → `Gunakan subagent transly-reviewer untuk review perubahan milestone ini.` Perbaiki semua blocker dulu.
5. Checklist lulus → `git add -A && git commit -m "M<n>: <ringkas>"`.
6. Macet lebih dari 2 kali → berhenti, bawa ke chat Claude.ai dengan format "Laporan masalah" di bawah, bukan seluruh log.
7. Agen wajib mengikuti "Protokol kerja" di CLAUDE.md. Jika laporannya melebar, ingatkan: `Ikuti format laporan di CLAUDE.md.`

## Langkah 0 — Persiapan (sekali saja)

- [ ] JDK 17 terpasang (`java -version`)
- [ ] Android SDK command-line tools + `platform-tools`; `ANDROID_HOME` diset; `adb version` jalan
- [ ] Android CLI terpasang (d.android.com/tools/agents), lalu `android init`
- [ ] Skill resmi Android: `android skills list`, lalu pasang yang berkaitan dengan edge-to-edge, R8, dan testing (`android skills add --skill=<nama>`)
- [ ] VS Code + ekstensi Kotlin dan Gradle
- [ ] HP: Developer options → USB debugging (atau Wireless debugging) → `adb devices` menampilkan HP
- [ ] HP tes = **Infinix Hot 50 Pro (XOS, Helio G100, arm64)**. Cek versi di Settings → About phone (Android 14 atau 15). Di Developer options aktifkan juga "Install via USB" jika ada.
- [ ] Selalu pasang lewat `adb`/`installDebug`. Jangan kirim APK lewat WhatsApp/Drive (bisa diblokir Play Protect dan memicu restricted settings).
- [ ] Folder `Transly/` berisi CLAUDE.md, docs/ (ARCHITECTURE.md, BUILD_GUIDE.md), .claude/skills/ (3 skill), .claude/agents/ (2 agen), sudah `git init`
- [ ] Opsional: `claude plugin marketplace add Kotlin/kotlin-agent-skills` lalu `claude plugin install kotlin-agent-skills@Kotlin`

Buka terminal di folder `Transly/`, jalankan `claude`.

---

## M0 — Kerangka build

```text
Ikuti Protokol kerja di CLAUDE.md; laporan akhir sesuai formatnya.
Kerjakan milestone M0 dari docs/BUILD_GUIDE.md. Baca CLAUDE.md dan docs/ARCHITECTURE.md (bagian "Struktur proyek tervalidasi" dan "Tech stack final").

Buat kerangka proyek Android satu modul :app dengan package dev.transly.app:

- Gradle wrapper (pakai `gradle wrapper` jika Gradle terpasang; jika tidak, buat proyek dengan Android CLI `android create` lalu sesuaikan ke struktur ARCHITECTURE.md), settings.gradle.kts, build.gradle.kts root + app, gradle.properties, .gitignore
- gradle/libs.versions.toml dengan versi stabil terbaru (cek dokumentasi/Android CLI, jangan menebak): AGP, Kotlin, Compose BOM, Material 3, activity-compose, core-ktx, lifecycle, DataStore Preferences, ML Kit translate, kotlinx-coroutines-android, kotlinx-coroutines-play-services, JUnit. Daftar ini sudah disetujui; jangan tambah library lain.
- minSdk 26, compileSdk/targetSdk = API stabil terbaru, JDK 17, R8 aktif untuk release
- AndroidManifest: hanya izin INTERNET, allowBackup=false, MainActivity Compose edge-to-edge berisi teks "Transly" saja
- Semua folder paket dari struktur di ARCHITECTURE.md boleh dibuat kosong; JANGAN mengimplementasi fitur

Selesai jika ./gradlew :app:assembleDebug sukses. Jalankan skill transly-verify bagian 1–2, laporkan ukuran APK debug sebagai baseline, lalu berhenti.
```

Checklist: build sukses · aplikasi terbuka di HP (`./gradlew :app:installDebug`) · ukuran APK dicatat.

---

## M1 — Service + bubble

```text
Ikuti Protokol kerja di CLAUDE.md; laporan akhir sesuai formatnya.
Kerjakan milestone M1 dari docs/BUILD_GUIDE.md. Pakai skill transly-android-dev dan android-a11y-overlay. HP tes: Infinix Hot 50 Pro (XOS, Transsion).

Implementasi:
1. TranslyAccessibilityService + res/xml/accessibility_service_config.xml sesuai ARCHITECTURE.md. Di onServiceConnected set eventTypes = 0.
2. OverlayController (state Idle saja dulu) + BubbleView: TYPE_ACCESSIBILITY_OVERLAY, ~48dp, bisa digeser, snap ke tepi, auto-redup setelah 3 detik. Tap bubble cukup Log "bubble tap" (tanpa teks layar). Posisi bubble disimpan di Prefs (DataStore).
3. SettingsScreen (Compose, satu halaman): status service aktif/tidak, tombol buka Accessibility Settings, kartu onboarding Android 13+ "Allow restricted settings" (dengan tombol buka App info), toggle tampilkan bubble. Pakai skill android-anti-slop-copy untuk UI jika tersedia.
4. Penghitung event di onAccessibilityEvent; nilainya di-log hanya saat bubble di-tap (tanpa timer). Saat idle nilainya harus tetap.
5. Kartu onboarding "Agar tidak dimatikan sistem" (tampil jika Build.MANUFACTURER mengandung infinix/tecno/itel, atau selalu di bagian bawah): langkah singkat untuk XOS — baterai Transly "Tanpa batasan", izinkan auto-start, kunci Transly di Recent apps, kecualikan dari pembersih (Phone Master). Tombol: buka App info (ACTION_APPLICATION_DETAILS_SETTINGS) dan pengaturan optimasi baterai (ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS). DILARANG izin REQUEST_IGNORE_BATTERY_OPTIMIZATIONS. Nama menu XOS bisa berbeda per versi; tulis teks generik, jangan menebak nama menu persis.

Jangan implementasi pembacaan teks atau terjemahan. Jalankan transly-verify, lalu berhenti dan beri tahu saya langkah tes manual di HP.
```

Checklist: service muncul di Settings → Accessibility · onboarding restricted settings benar · bubble tampil tanpa izin overlay, bisa digeser · hitungan event tidak bertambah saat idle · **setelah layar mati 30 menit dan setelah restart HP, service masih aktif** (jika mati, ikuti kartu XOS lalu ulangi).

Jika service sering mati di XOS walau langkah kartu sudah diikuti, bawa ke chat dengan format Laporan masalah.

---

## M2 — Baca teks

```text
Ikuti Protokol kerja di CLAUDE.md; laporan akhir sesuai formatnya.
Kerjakan milestone M2 dari docs/BUILD_GUIDE.md. Pakai skill transly-android-dev dan android-a11y-overlay.

Implementasi:
1. TextBlock, ScreenReader (node terlihat dari windows, batas kedalaman 40 dan 150 blok, lewati isPassword dan paket sendiri), TextFilter (Kotlin murni, aturan di skill android-a11y-overlay).
2. Daftar pengecualian aplikasi di Prefs + UI di SettingsScreen (pilih dari aplikasi terpasang). Daftar aplikasi lewat `<queries>` intent MAIN/LAUNCHER; DILARANG QUERY_ALL_PACKAGES. Isi default: tidak ada.
3. Tap bubble → OverlayController masuk Capturing → Log jumlah blok, jumlah tersaring, dan durasi ms. JANGAN log isi teks.
4. Unit test TextFilterTest yang mencakup: angka/harga, URL, email, emoji, 1 karakter, kalimat Inggris, kalimat Indonesia.

Jangan implementasi terjemahan atau overlay. Jalankan transly-verify, lalu berhenti.
```

Checklist: jumlah blok masuk akal di Chrome, Instagram, Play Store, Settings, satu aplikasi berita · aplikasi dikecualikan = 0 blok · tes lulus.

---

## M3 — Terjemahan

```text
Ikuti Protokol kerja di CLAUDE.md; laporan akhir sesuai formatnya.
Kerjakan milestone M3 dari docs/BUILD_GUIDE.md. Pakai skill transly-android-dev dan android-a11y-overlay.

Implementasi:
1. TranslationEngine: ML Kit EN→ID, StateFlow status model (belum ada / mengunduh / siap / gagal), downloadModelIfNeeded dengan opsi Wi-Fi saja dari Prefs, close() di onDestroy.
2. TranslationCache: LruCache 500 entri, kunci dinormalisasi; unit test TranslationCacheTest.
3. SettingsScreen: kartu status model + tombol unduh/ulangi.
4. Alur tap: Capturing → Translating (cache dulu, sisanya paralel dengan Semaphore(4)) → Log jumlah hit, miss, durasi ms. JANGAN log teks.

Belum perlu overlay visual. Jalankan transly-verify, lalu berhenti.
```

Checklist: model terunduh via Wi-Fi · terjemahan jalan dalam mode pesawat · tap kedua di layar sama = hit tinggi · tes lulus.

---

## M4 — Overlay (pakai plan mode)

```text
Ikuti Protokol kerja di CLAUDE.md; laporan akhir sesuai formatnya.
Kerjakan milestone M4 dari docs/BUILD_GUIDE.md. Pakai skill transly-android-dev dan android-a11y-overlay. Buat rencana dulu sebelum menulis kode.

Implementasi:
1. TextFitter (Kotlin murni, fungsi ukur diinjeksi): turunkan ukuran font sampai muat atau minimum 9sp, lalu kotak melebar ke bawah. Unit test TextFitterTest.
2. TranslationOverlayView: satu Canvas, StaticLayout per blok, gaya pill semi-opaque (default) dan outline (dari Prefs), koreksi koordinat dengan getLocationOnScreen overlay, render progresif (hasil cache langsung, sisanya invalidate per hasil).
3. OverlayController lengkap: Idle → Capturing → Translating → Showing → Idle. Di Showing subscribe event scroll/window; tap overlay (ditelan), scroll, back, home, ganti aplikasi → Idle dan eventTypes kembali 0. Tap bubble saat proses membatalkan job.
4. Long-press bubble = mode intip (tampil selama ditahan).
5. Log waktu tap → blok pertama tampil (ms).

Jalankan transly-verify, lalu berhenti dan beri tahu saya langkah tes manual.
```

Checklist: posisi tepat (termasuk notch, landscape, split-screen) · teks panjang terbaca · tap/scroll/back/home menutup · intip bekerja · waktu ke blok pertama < 300 ms untuk layar ter-cache.

---

## M5 — Rapikan & ukur

```text
Ikuti Protokol kerja di CLAUDE.md; laporan akhir sesuai formatnya.
Kerjakan milestone M5 dari docs/BUILD_GUIDE.md. Pakai skill transly-android-dev dan transly-verify.

1. TranslyTileService (Quick Settings tile: tampil/sembunyikan bubble) dan dukungan tombol Accessibility sistem (flagRequestAccessibilityButton) sebagai pemicu terjemahan.
2. SettingsScreen final: slider opacity bubble, pilihan gaya teks, Wi-Fi saja, daftar pengecualian, status lengkap.
3. Release build: R8 + shrinkResources, proguard-rules untuk ML Kit bila perlu, split ABI arm64-v8a. Laporkan ukuran APK vs baseline M0.
4. Jalankan transly-verify penuh (bagian 1–4).

Berhenti dan laporkan tabel hasil.
```

Setelah M5 lulus, pasang android-review untuk audit akhir (opsional):

```bash
claude plugin marketplace add liuyi0808/android-review
claude plugin install android-review
```
Lalu minta: `Jalankan audit security-audit, performance, dan kotlin-quality dari android-review. Abaikan saran yang melanggar CLAUDE.md (DI framework, multi-modul). Laporkan temuan prioritas tinggi saja.`

Checklist: tile & tombol Accessibility jalan · APK release terpasang · pemakaian baterai 1 hari wajar · audit tanpa temuan tinggi.

---

## Laporan masalah (untuk dibawa ke chat)

```text
Milestone: M_
Yang diharapkan: ...
Yang terjadi: ...
Error (maks 20 baris terakhir): ...
Sudah dicoba: ...
HP / Android: ...
```
