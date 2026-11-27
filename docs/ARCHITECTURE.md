# Transly — Analisis PRD & Arsitektur Tervalidasi

Per 26 November 2026

## Ringkasan

PRD Transly layak dibangun: pendekatan Accessibility Service + ML Kit on-device + Kotlin murni adalah pilihan yang benar untuk aplikasi pribadi yang ringan. Ada lima perubahan yang membuatnya lebih sederhana, lebih hemat, dan lebih kecil risikonya:

1. **Hapus `OverlayService` dan izin `SYSTEM_ALERT_WINDOW`.** AccessibilityService boleh menggambar window `TYPE_ACCESSIBILITY_OVERLAY` tanpa izin overlay. Bubble dan overlay terjemahan cukup dimiliki satu service. Efeknya: satu izin lebih sedikit, satu service lebih sedikit, dan tidak perlu foreground service (tidak ada notifikasi permanen, tidak ada aturan FGS type di Android 14+).
2. **Idle yang benar-benar 0%.** Saat overlay mati, set `eventTypes = 0` lewat `setServiceInfo()` sehingga sistem berhenti mengirim event. Event hanya disubscribe saat Transly sedang aktif.
3. **Mode v1 = snapshot, bukan live.** Tap → ambil teks → terjemahkan → tampilkan. Begitu layar scroll atau berganti window, overlay hilang otomatis. Mode live (ikut scroll) dipindah ke v1.1. Ini menghilangkan kontradiksi di PRD antara "tap untuk translate" dan "debounce saat scroll".
4. **Teks harus muat di kotak.** Bahasa Indonesia biasanya lebih panjang dari Inggris. Overlay butuh auto-fit ukuran font (dengan batas minimum), plus latar semi-opaque agar tetap terbaca.
5. **Privasi diterapkan di kode, bukan cuma di klaim.** Lewati node password, lewati aplikasi milik sendiri, sediakan daftar aplikasi yang dikecualikan (perbankan, password manager), dan jangan menulis teks layar ke log.

Perlu diketahui sejak awal: di Android 13+, APK yang diinstal di luar Play Store (sideload) harus diizinkan lewat **App info → ⋮ → Allow restricted settings** sebelum toggle Accessibility bisa diaktifkan. Ini wajib masuk ke onboarding di halaman pengaturan.

## Yang sudah tepat di PRD

- **Accessibility tree, bukan OCR.** Lebih akurat (teks asli, bukan hasil tebakan piksel), tanpa izin MediaProjection, tanpa dialog "mulai merekam layar" setiap kali dipakai, dan jauh lebih hemat CPU.
- **Kotlin murni.** Argumen menolak Flutter sudah benar: Accessibility dan WindowManager adalah API native, jadi Flutter cuma menambah engine dan satu bahasa lagi.
- **Custom `View` untuk overlay, Compose cuma untuk halaman pengaturan.** Overlay yang digambar ulang sering lebih murah lewat satu `Canvas` + `StaticLayout` daripada pohon Compose.
- **`LruCache` di memori.** UI aplikasi mengulang teks yang sama terus-menerus (tombol, menu, label), jadi tingkat cache hit-nya akan tinggi. Tidak perlu database.
- **Ruang lingkup v1 yang sempit.** Satu arah bahasa (EN → ID), satu halaman, tanpa akun. Ini yang membuat proyek bisa selesai.
- **Mengakui batas.** Game dan video tidak punya text node; PRD jujur menaruh OCR di versi berikutnya.

## Temuan kritis & koreksi teknis

Ada dua belas poin. Poin 1–4 mengubah arsitektur; sisanya detail implementasi yang akan jadi bug kalau diabaikan.

| # | Area | Masalah di PRD | Koreksi | Prioritas |
| --- | --- | --- | --- | --- |
| 1 | Overlay | `OverlayService` + izin overlay terpisah dari AccessibilityService | Semua window dibuat oleh AccessibilityService dengan `TYPE_ACCESSIBILITY_OVERLAY`; hapus `OverlayService` dan `SYSTEM_ALERT_WINDOW` | Tinggi |
| 2 | Baterai | "Idle = 0% CPU" tidak otomatis; service tetap menerima event selama aktif | Default `eventTypes = 0`; aktifkan `TYPE_VIEW_SCROLLED`, `TYPE_WINDOW_STATE_CHANGED`, `TYPE_WINDOWS_CHANGED` hanya saat overlay tampil | Tinggi |
| 3 | Alur | Tap-to-translate dan debounce-saat-scroll dicampur | v1: snapshot + auto-dismiss saat scroll/ganti window. v1.1: mode live dengan debounce | Tinggi |
| 4 | Dismiss | "Tap di mana saja → hilang" bertentangan dengan overlay yang tembus sentuh | Overlay menangkap satu tap untuk menutup diri (tap itu tidak diteruskan). Scroll/back/home juga menutup lewat event accessibility | Tinggi |
| 5 | Onboarding | Tidak menyebut restricted settings | Halaman pengaturan menampilkan langkah "Allow restricted settings" untuk Android 13+ sebelum tombol buka Accessibility Settings | Tinggi |
| 6 | Tata letak | Terjemahan lebih panjang dari kotak aslinya | Auto-fit: kecilkan font sampai batas minimum (mis. 9sp), lalu izinkan kotak melebar ke bawah; latar semi-opaque | Sedang |
| 7 | Privasi | Belum ada aturan teks sensitif | Lewati `isPassword`, paket sendiri, dan daftar pengecualian; tanpa log teks; `allowBackup=false` | Sedang |
| 8 | Filter | Semua node diterjemahkan | Lewati teks kosong, angka/harga, URL, email, emoji saja, 1 karakter, dan teks yang sudah berbahasa Indonesia (heuristik kata umum) | Sedang |
| 9 | Koordinat | Bounding box langsung dipakai | `getBoundsInScreen()` lalu dikoreksi dengan posisi window overlay (status bar, cutout, mode split-screen). Hanya node `isVisibleToUser` dan yang irisannya dengan layar tidak kosong | Sedang |
| 10 | ML Kit | Model dianggap selalu siap | Status model (belum ada / mengunduh / siap) tampil di pengaturan; unduh via Wi-Fi; model per bahasa sekitar 30 MB. Kualitasnya di bawah Google Translate online karena tanpa konteks kalimat | Sedang |
| 11 | Ukuran APK | "Ultra-ringan", "bubble < 5 KB" | Library ML Kit membawa native lib, jadi APK realistis beberapa MB. Aktifkan R8 + shrinkResources dan bangun per-ABI (arm64-v8a) untuk perangkat sendiri. Ukur dan catat angkanya, jangan cuma diklaim | Rendah |
| 12 | Penamaan | Package `com.kamu.transly` | Ganti ke ID milikmu sebelum build pertama; applicationId sulit diganti setelah dipasang | Rendah |

Catatan: poin 1 adalah perilaku API Android yang terdokumentasi (window type khusus accessibility service, tersedia sejak API 22). Ukuran model ML Kit dan ukuran APK harus diukur di build pertama, bukan diambil dari angka di sini.

## Ide peningkatan (brilian tapi tetap ringan)

Semua ide di bawah ini tidak menambah library baru. Yang bertanda **v1** murah dan sebaiknya ikut di rilis pertama.

| Ide | Cara kerja | Kenapa bagus | Versi |
| --- | --- | --- | --- |
| Tahan untuk mengintip | Long-press bubble = terjemahan tampil selama ditahan, hilang saat dilepas | Membandingkan EN↔ID secepat kedipan, tanpa perlu tap untuk menutup | v1 |
| Render progresif | Hasil dari cache langsung digambar; sisanya muncul satu per satu begitu ML Kit selesai, dengan placeholder tipis | Terasa instan walau ada 40 teks di layar | v1 |
| Tombol Accessibility sistem | `FLAG_REQUEST_ACCESSIBILITY_BUTTON` + shortcut gesture | Pemicu alternatif tanpa bubble; tidak menutupi konten | v1 |
| Quick Settings tile | `TileService` untuk menyalakan/mematikan bubble | Bubble tidak perlu tampil terus | v1 |
| Bubble auto-redup | Bubble menempel ke tepi dan transparan setelah 3 detik tidak disentuh | Tidak mengganggu saat membaca | v1 |
| Pengecualian per aplikasi | Daftar paket yang tidak pernah dibaca (bank, password manager) | Privasi nyata, sekaligus lebih cepat | v1 |
| Gabung baris paragraf | Node bersaudara yang bertumpuk vertikal dan berjarak rapat digabung sebelum diterjemahkan, lalu ditampilkan di satu kotak gabungan | Terjemahan per kalimat jauh lebih bagus daripada per baris | v1.1 |
| Mode live | Event scroll → debounce 150 ms → ambil ulang hanya node baru → cache menangani sisanya | Seperti "Translate this page" yang ikut scroll | v1.1 |
| Ketuk satu blok | Tap blok terjemahan → kartu kecil berisi teks asli + terjemahan + tombol salin | Pengganti fallback "kartu paragraf" di PRD | v1.1 |
| Cache tersimpan | Simpan 500 entri teratas ke file kecil saat service mati | Teks UI yang sama langsung muncul setelah HP restart | v1.2 |
| OCR fallback | ML Kit Text Recognition hanya untuk window tanpa text node | Menutup celah game/gambar | v2 |

## Arsitektur revisi & alur runtime

Semua komponen hidup di dalam satu AccessibilityService; halaman pengaturan (MainActivity) hanya menulis ke Prefs dan menampilkan status.

```text
                       ┌──────────────── TranslyAccessibilityService ─────────────────┐
                       │                                                               │
                       │  BubbleView ───tap──▶ OverlayController ◀──── Prefs           │
                       │  (tap / tahan)        (Idle → Showing)       (DataStore)       │
                       │                              │                                │
                       │                              ▼                                │
 Aplikasi lain ───────▶│  ScreenReader ──▶ TextFilter ──▶ TranslationCache             │
 (accessibility tree)  │  (node → blok)    (password,     (LruCache 500)               │
                       │                    angka, URL)     │hit         │miss          │
                       │                                    ▼            ▼              │
 Layar HP ◀────────────│  Overlay terjemahan ◀──terjemahan── TranslationEngine         │
 (di atas teks asli)   │  (Canvas + TextFitter)              (ML Kit EN→ID lokal)       │
                       │                                            ▲                   │
                       └────────────────────────────────────────────┼───────────────────┘
                                                                    │
                                                           Model ML Kit
                                                           (sekali unduh, offline)
```

Tap bubble memicu controller untuk membaca node yang terlihat, menyaringnya, lalu mengambil terjemahan dari cache. Teks yang belum ada di cache dikirim ke ML Kit dan digambar begitu selesai. Satu-satunya akses jaringan adalah unduhan model pertama kali.

## Struktur proyek tervalidasi

Tetap satu modul `:app`, tapi 7 file dipecah menjadi sekitar 15 file kecil. Tujuannya: logika murni (filter, cache, fitting teks) bisa dites dengan unit test biasa tanpa HP, dan agen AI bisa mengubah satu file tanpa menyentuh yang lain. `OverlayService.kt` dihapus.

```text
Transly/
├── CLAUDE.md                         # aturan proyek untuk agen (lihat bagian skill)
├── .claude/skills/                   # skill khusus proyek (opsional, bisa juga di akun)
├── .gitignore
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
├── gradle/
│   ├── libs.versions.toml            # version catalog: semua versi di satu tempat
│   └── wrapper/
├── gradlew / gradlew.bat
└── app/
    ├── build.gradle.kts
    ├── proguard-rules.pro
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml
        │   ├── java/dev/transly/app/
        │   │   ├── ui/
        │   │   │   ├── MainActivity.kt           # host Compose, edge-to-edge
        │   │   │   ├── SettingsScreen.kt         # satu halaman: status, onboarding, opsi
        │   │   │   └── SetupState.kt             # cek: accessibility aktif? model siap?
        │   │   ├── service/
        │   │   │   └── TranslyAccessibilityService.kt  # lifecycle + ganti eventTypes
        │   │   ├── capture/
        │   │   │   ├── TextBlock.kt              # data class(text, bounds, windowId)
        │   │   │   ├── ScreenReader.kt           # jelajah node yang terlihat → List<TextBlock>
        │   │   │   └── TextFilter.kt             # Kotlin murni: password, angka, URL, sudah-ID
        │   │   ├── translate/
        │   │   │   ├── TranslationEngine.kt      # ML Kit + StateFlow status model
        │   │   │   └── TranslationCache.kt       # LruCache 500 entri
        │   │   ├── overlay/
        │   │   │   ├── OverlayController.kt      # state machine + add/remove window
        │   │   │   ├── BubbleView.kt             # drag, tap, long-press, snap ke tepi
        │   │   │   ├── TranslationOverlayView.kt # satu Canvas, semua blok
        │   │   │   └── TextFitter.kt             # hitung ukuran font yang muat
        │   │   ├── tile/
        │   │   │   └── TranslyTileService.kt     # Quick Settings tile
        │   │   └── data/
        │   │       └── Prefs.kt                  # DataStore
        │   └── res/
        │       ├── values/ (strings, colors, themes)
        │       └── xml/accessibility_service_config.xml
        └── test/java/dev/transly/app/
            ├── TextFilterTest.kt
            ├── TranslationCacheTest.kt
            └── TextFitterTest.kt
```

**Aturan dependensi antar paket** (agar tetap rapi tanpa multi-modul):

- `capture`, `translate`, dan `TextFitter` tidak boleh mengimpor `overlay` atau `ui`.
- Hanya `service` yang memegang `AccessibilityService`; kelas lain menerima `AccessibilityNodeInfo` atau `WindowManager` sebagai parameter.
- `TextFilter`, `TranslationCache`, dan `TextFitter` tidak bergantung pada Android framework (fungsi ukur teks diinjeksi), sehingga bisa dites di JVM.

**State machine overlay** (dipegang `OverlayController`):

1. `Idle` — hanya bubble; `eventTypes = 0`.
2. `Capturing` — baca node, filter, bentuk `TextBlock`.
3. `Translating` — cache hit langsung digambar, sisanya dikirim ke ML Kit secara paralel.
4. `Showing` — overlay tampil; event scroll/window disubscribe.
5. Tap overlay, scroll, back, home, atau ganti aplikasi → kembali ke `Idle`.

**Inti `accessibility_service_config.xml`:**

```xml
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:accessibilityEventTypes="typeWindowStateChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:accessibilityFlags="flagRetrieveInteractiveWindows|flagRequestAccessibilityButton"
    android:canRetrieveWindowContent="true"
    android:notificationTimeout="100"
    android:description="@string/a11y_description"
    android:settingsActivity="dev.transly.app.ui.MainActivity" />
```

(`eventTypes` di XML hanya titik awal; service langsung menimpanya menjadi 0 di `onServiceConnected()` dan mengaktifkannya kembali saat overlay tampil.)

**Izin di manifest:** `<uses-permission>` hanya `INTERNET` (untuk unduh model). Atribut `android:permission` pada deklarasi komponen wajib: `BIND_ACCESSIBILITY_SERVICE` pada service, `BIND_QUICK_SETTINGS_TILE` pada tile. Daftar aplikasi terpasang memakai `<queries>` intent MAIN/LAUNCHER. Dilarang: `SYSTEM_ALERT_WINDOW`, `FOREGROUND_SERVICE`, `POST_NOTIFICATIONS`, `QUERY_ALL_PACKAGES`.

## Tech stack final & setup VS Code

Stack PRD dipertahankan, dengan tiga perubahan: overlay lewat AccessibilityService, version catalog, dan Android CLI resmi dari Google sebagai pengganti fitur Android Studio di VS Code.

| Kebutuhan | Pilihan final | Perubahan dari PRD |
| --- | --- | --- |
| Bahasa | Kotlin (versi stabil terbaru, K2) | — |
| UI pengaturan | Jetpack Compose + Material 3 (via Compose BOM) | Tambah edge-to-edge (wajib saat target API 35+) |
| Bubble & overlay | Custom `View` + `WindowManager`, `TYPE_ACCESSIBILITY_OVERLAY` | Tanpa `OverlayService` dan izin overlay |
| Baca teks | `AccessibilityService` dengan `eventTypes` dinamis | Idle tanpa event |
| Terjemahan | ML Kit Translation on-device | Status model ditampilkan; unduh via Wi-Fi |
| Pengaturan | DataStore Preferences | — |
| Cache | `LruCache` 500 entri | Opsional disimpan ke file di v1.2 |
| Async | Coroutines + Flow; `kotlinx-coroutines-play-services` untuk `Task.await()` | Tambah adapter `await()` |
| Build | Gradle wrapper + `gradle/libs.versions.toml` | Tambah version catalog |
| SDK | minSdk 26, compileSdk/targetSdk = API stabil terbaru | Aplikasi pribadi tidak terikat aturan target Play Store, tapi tetap ikuti yang terbaru |
| JDK | 17 | — |
| Editor | VS Code + Kotlin LSP + Gradle CLI + adb | Tambah Android CLI |
| Tes | JUnit untuk logika murni; uji manual di HP sendiri dengan checklist | Tambah unit test |

**Setup VS Code tanpa Android Studio:**

1. Pasang JDK 17 dan Android command-line tools; set `ANDROID_HOME` dan tambahkan `platform-tools` ke `PATH`.
2. Pasang [Android CLI](https://developer.android.com/tools/agents) (stabil 1.0). Alat ini dibuat untuk agen seperti Claude Code: membuat proyek dari template resmi, menjalankan aplikasi, dan berinteraksi dengan perangkat dari terminal. Jalankan `android init`, lalu `android skills list` untuk melihat skill resmi.
3. Ekstensi VS Code: Kotlin (LSP resmi JetBrains) dan Gradle. Compose Preview tidak tersedia di VS Code; cek UI langsung di HP.
4. Aktifkan USB debugging atau wireless debugging di HP, lalu `adb devices`.
5. Siklus kerja: `./gradlew :app:installDebug` → aktifkan service di HP → `adb logcat -s Transly` (tag log khusus, tanpa isi teks layar).
6. Setelah setiap install ulang, Android biasanya mematikan accessibility service. Ini normal; aktifkan lagi lewat pengaturan (atau `adb shell settings put secure enabled_accessibility_services ...` untuk mempercepat tes).

## Milestone & kriteria validasi

Enam milestone, masing-masing berakhir dengan sesuatu yang bisa dicoba di HP. Lanjut ke milestone berikutnya hanya setelah semua checklist-nya dicentang.

**M0 — Kerangka build**

- [ ] `./gradlew :app:assembleDebug` sukses dari terminal VS Code
- [ ] APK terpasang dan halaman pengaturan kosong terbuka
- [ ] Ukuran APK debug dicatat sebagai baseline

**M1 — Service + bubble**

- [ ] Service muncul di Settings → Accessibility; onboarding restricted settings bekerja di Android 13+
- [ ] Bubble tampil tanpa izin overlay, bisa digeser, menempel ke tepi
- [ ] Saat idle, service tidak menerima event (dicek lewat log hitungan event)

**M2 — Baca teks**

- [ ] Tap bubble → log menampilkan jumlah blok dan bounds (tanpa isi teks) di 5 aplikasi: Chrome, Instagram, Play Store, Settings, satu aplikasi berita
- [ ] Node password dan aplikasi di daftar pengecualian tidak pernah dibaca
- [ ] Unit test `TextFilter` lulus

**M3 — Terjemahan**

- [ ] Status model tampil di pengaturan; unduh model berhasil via Wi-Fi
- [ ] Terjemahan berjalan dalam mode pesawat setelah model terunduh
- [ ] Tap kedua di layar yang sama memakai cache (dicek dari log hit/miss); unit test cache lulus

**M4 — Overlay**

- [ ] Terjemahan tampil tepat di atas teks asli, termasuk di HP dengan notch dan saat split-screen
- [ ] Teks yang lebih panjang tetap terbaca (auto-fit); unit test `TextFitter` lulus
- [ ] Tap, scroll, back, home menutup overlay; long-press bubble = intip
- [ ] Waktu dari tap sampai blok pertama tampil dicatat (target: di bawah 300 ms untuk layar yang sudah ter-cache)

**M5 — Rapikan & ukur**

- [ ] Build release dengan R8 + shrinkResources; ukuran APK dicatat dan dibandingkan dengan baseline M0
- [ ] Pemakaian baterai satu hari dicek di Settings → Battery
- [ ] Audit keamanan & privasi lewat skill review (lihat bagian berikutnya)
- [ ] Quick Settings tile dan tombol Accessibility berfungsi

## Analisis skill eksternal

Dari empat usulan, pasang dua (A dan B, dengan batasan), lewati dua (C dan D), dan tambahkan skill resmi Android dari Google (E) yang paling relevan untuk proyek ini.

| Usulan | Apa isinya | Cocok untuk Transly? | Keputusan |
| --- | --- | --- | --- |
| E. [Android skills resmi](https://github.com/android/skills) (Google) | Sekitar 20 skill resmi lewat Android CLI: edge-to-edge, AGP 9, analisis konfigurasi R8, setup testing, dll. | Sangat cocok: edge-to-edge dan R8 langsung terpakai, dan ini dirawat oleh tim Android | **Pasang (tambahan baru)** |
| A. [Kotlin Agent Skills](https://github.com/Kotlin/kotlin-agent-skills) | Repo resmi organisasi Kotlin (status incubator), sekitar 5–6 skill: toolchain Kotlin, migrasi AGP 9, dll. Sebagian untuk backend (JPA) | Sedang: toolchain dan AGP 9 berguna; skill backend tidak terpakai. Klaim "menyediakan Kotlin documentation MCP" belum terverifikasi, cek setelah install | **Opsional** |
| B. [android-review](https://github.com/liuyi0808/android-review) (liuyi0808) | 7 skill audit: architecture, compose-ui, kotlin-quality, performance, play-store, privacy-audit, security-audit (OWASP MASVS) | Sebagian: performance, kotlin-quality, compose-ui, security-audit berguna di M5. Skill architecture menganjurkan Clean Architecture + Hilt (bertentangan dengan desain minimal kita); play-store dan privacy-audit ditujukan ke aplikasi pinjaman. Repo komunitas kecil (12 bintang) | **Ditunda ke M5, pakai selektif** |
| C. [anti-ai-slop-ui](https://github.com/rwcod/anti-ai-slop-ui) + [unslop-anything](https://github.com/Pacheche/unslop-anything) | Gerbang kualitas desain UI | Tidak cocok: fokus web (shadcn/Tailwind); scanner unslop hanya membaca HTML/CSS/JSX/Vue/Svelte, bukan Kotlin/Compose. Masing-masing 1 bintang, dan perintahnya memasang global dengan `-y` (tanpa konfirmasi) | **Lewati** |
| D. [mobile-security-skill](https://github.com/harshdhamaniya/mobile-security-skill) | 1 skill + 18 agen pentest (jadx, Frida, bypass SSL pinning, iOS, backend API) | Berlebihan: Transly tidak punya backend, akun, atau trafik selain unduh model. 0 bintang saat dicek. Agen-agen ini menjalankan alat dual-use | **Lewati** (B security-audit + checklist privasi sudah cukup) |

**Perintah pemasangan yang direkomendasikan:**

```bash
# E. Android CLI + skill resmi (lihat d.android.com/tools/agents untuk installer per OS)
android init
android skills list
android skills add --skill=<nama-skill>   # mis. edge-to-edge, R8, testing

# A. Kotlin Agent Skills (opsional)
claude plugin marketplace add Kotlin/kotlin-agent-skills
claude plugin install kotlin-agent-skills@Kotlin

# B. android-review (nanti di M5; baca SKILL.md-nya dulu)
claude plugin marketplace add liuyi0808/android-review
claude plugin install android-review
```

**Aturan aman memasang skill pihak ketiga:** skill adalah instruksi yang akan diikuti agen, jadi baca `SKILL.md` sebelum memasang, utamakan pemasangan per-proyek daripada global (`-g`), dan hindari flag `-y` untuk repo yang belum kamu kenal. Di `CLAUDE.md` proyek, tulis bahwa arsitektur Transly sengaja tanpa DI framework dan tanpa multi-modul, supaya saran dari skill review tidak menarik proyek ke arah yang lebih berat.

## Skill agen kustom Transly

Tiga skill khusus mengisi celah yang tidak ditutup skill eksternal: aturan proyek ini, pola Accessibility + overlay (jarang dibahas skill umum), dan verifikasi di HP.

| Skill | Dipakai saat | Isi utama |
| --- | --- | --- |
| `transly-android-dev` | Menulis atau mengubah kode Transly | Arsitektur, aturan dependensi antar paket, state machine, larangan (tanpa Hilt, tanpa OverlayService, tanpa log teks), siklus build/install |
| `android-a11y-overlay` | Mengerjakan AccessibilityService, overlay, atau ML Kit Translation | Pola kode `TYPE_ACCESSIBILITY_OVERLAY`, `eventTypes` dinamis, penjelajahan node, koreksi koordinat, auto-fit teks, jebakan umum |
| `transly-verify` | Menutup milestone atau sebelum menyatakan fitur selesai | Build, unit test, install, cek log, audit privasi lewat grep, ukur APK, checklist milestone |

**Isi `CLAUDE.md` proyek:** sumber kebenaran ada di file `CLAUDE.md` di root proyek (bukan disalin ke sini agar tidak melenceng). Memuat aturan proyek dan bagian "Protokol kerja".

## Keputusan final

Semua keputusan v1 dikunci per 26 Nov 2026. HP tes = Infinix Hot 50 Pro (XOS, Helio G100, arm64). Package name boleh diganti sebelum M0, setelah itu dianggap final.

| Keputusan | Pilihan final | Alasan |
| --- | --- | --- |
| Arsitektur | Satu AccessibilityService yang memegang bubble + overlay (`TYPE_ACCESSIBILITY_OVERLAY`) | Tanpa izin overlay, tanpa foreground service, tanpa notifikasi |
| Mode v1 | Snapshot (tap → tampil → hilang saat scroll) + long-press bubble = intip | Sederhana dan hemat; mode live menyusul di v1.1 |
| Tap di overlay | Ditelan untuk menutup overlay | Mencegah klik tidak sengaja ke aplikasi di bawahnya |
| Gaya teks default | Pill semi-opaque (±85%); outline tetap bisa dipilih | Kedua gaya sama-sama menutupi teks asli; pill terbaca di latar ramai. Perbandingan EN↔ID lewat intip |
| Pemicu | Bubble + Quick Settings tile + tombol Accessibility sistem | Bubble tidak perlu tampil terus |
| Package / applicationId | `dev.transly.app` (ganti sebelum M0 jika mau) | Sulit diganti setelah terpasang |
| SDK | minSdk 26; compileSdk/targetSdk = API stabil terbaru saat M0 | Cakupan luas, perilaku terbaru |
| Struktur | Satu modul, ±15 file, logika murni ber-unit-test | Kecil tapi bisa dites dan mudah diubah agen |
| Tooling agen | Wajib: Android CLI + skill resmi Android, 3 skill Transly, `android-anti-slop-copy` (UI), `CLAUDE.md`, 2 subagent. Opsional: Kotlin Agent Skills. Ditunda ke M5: android-review. Tidak dipasang: anti-slop web (rwcod/Pacheche), mobile-security | Sedikit skill = konteks bersih dan saran tidak saling bertabrakan |
| HP tes | Infinix Hot 50 Pro (XOS, Android 14/15) | ROM Transsion agresif mematikan service; onboarding anti-kill + restricted settings dicek di M1 |
| Subagent | `transly-reviewer` (sebelum commit), `android-build-fixer` (saat build gagal) di `.claude/agents/` | Review mata segar + log build di luar sesi utama |

## Sumber

- [Android CLI 1.0 & Android skills](https://developer.android.com/blog/posts/android-cli-now-stable-1-accelerate-developing-for-android-using-any-agent)
- [Repo Android skills resmi](https://github.com/android/skills)
- [Kotlin AI skills](https://kotlinlang.org/docs/kotlin-ai-skills.html) · [Kotlin/kotlin-agent-skills](https://github.com/Kotlin/kotlin-agent-skills)
- [liuyi0808/android-review](https://github.com/liuyi0808/android-review)
- [rwcod/anti-ai-slop-ui](https://github.com/rwcod/anti-ai-slop-ui) · [Pacheche/unslop-anything](https://github.com/Pacheche/unslop-anything)
- [harshdhamaniya/mobile-security-skill](https://github.com/harshdhamaniya/mobile-security-skill)
