# Transly
Aplikasi Android pribadi: terjemahan EN→ID in-place via AccessibilityService + ML Kit on-device.
Acuan: docs/ARCHITECTURE.md (keputusan final = bagian "Keputusan final"). Milestone: docs/BUILD_GUIDE.md.

## Aturan proyek
- Kotlin murni, satu modul :app, package `dev.transly.app`. Tanpa DI framework, multi-modul, atau library overlay.
- Semua window dibuat oleh AccessibilityService (TYPE_ACCESSIBILITY_OVERLAY). Dilarang: SYSTEM_ALERT_WINDOW, foreground service, notifikasi, QUERY_ALL_PACKAGES.
- `<uses-permission>` hanya INTERNET. Atribut `android:permission` pada deklarasi service (BIND_ACCESSIBILITY_SERVICE, BIND_QUICK_SETTINGS_TILE) wajib dan diizinkan. Daftar aplikasi memakai `<queries>` intent MAIN/LAUNCHER.
- Idle = eventTypes = 0, tanpa polling. Dilarang Timer/ticker/while(true)/postDelayed berulang yang jalan saat idle. Pengecualian: satu postDelayed untuk auto-redup bubble setelah disentuh.
- Jangan pernah me-log isi teks layar. Log hanya angka (jumlah, durasi ms, hit/miss). Tag: `Transly`.
- Logika murni (TextFilter, TranslationCache, TextFitter) wajib punya unit test.
- Semua versi di gradle/libs.versions.toml. Library yang tercantum di prompt M0 sudah disetujui; library lain wajib ditanyakan.
- Build: ./gradlew :app:installDebug. Tes: ./gradlew :app:testDebugUnitTest.
- Skill: transly-android-dev (menulis kode), android-a11y-overlay (service/overlay/ML Kit), transly-verify (sebelum selesai), android-anti-slop-copy (UI pengaturan, jika tersedia).
- Subagent: android-build-fixer saat build gagal; transly-reviewer setelah milestone, sebelum commit.

## Protokol kerja
1. **Satu tujuan:** kerjakan hanya milestone yang diminta. Ide di luar lingkup → satu baris di "Catatan" laporan, jangan dikerjakan.
2. **Validasi sebelum mengklaim:** setiap klaim "sudah jalan" harus didukung perintah yang benar-benar dijalankan beserta hasilnya. Yang tidak bisa dicek ditulis "belum dicek", bukan dianggap lulus.
3. **Versi & API:** jangan menebak versi library atau perilaku API. Cek dokumentasi resmi/Android CLI. Jika tidak bisa diverifikasi, tanyakan.
4. **Bertanya:** hanya jika keputusan tidak ada di CLAUDE.md/ARCHITECTURE.md dan salah tebak mahal. Maksimal 1 pertanyaan sekali jalan, berupa pilihan bernomor + rekomendasimu. Selain itu ambil default paling sesuai dokumen dan sebutkan dalam satu baris.
5. **Konfirmasi:** jika pengguna menjawab "ya/lanjut/ok", langsung kerjakan. Jangan mengulang rencana atau meminta konfirmasi kedua.
6. **Rencana (plan mode):** maksimal 10 poin, berisi file yang dibuat/diubah dan cara validasinya. Tanpa penjelasan latar belakang.
7. **Berhenti** jika: milestone selesai, 3 kali gagal pada masalah yang sama, atau butuh keputusan pengguna.
8. **Laporan akhir** (maks 15 baris, tanpa basa-basi, tanpa merangkum kode):
   - Status: SELESAI / BELUM / BUTUH KEPUTUSAN
   - File berubah: daftar path
   - Validasi: tabel perintah · hasil (lulus/gagal/belum dicek)
   - Tes manual di HP: langkah bernomor (jika ada)
   - Catatan: maks 3 baris
