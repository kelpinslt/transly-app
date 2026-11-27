---
name: android-a11y-overlay
description: Pola dan jebakan AccessibilityService yang membaca teks layar, menggambar TYPE_ACCESSIBILITY_OVERLAY, dan menerjemahkan dengan ML Kit on-device. Pakai saat mengerjakan kode service, overlay, atau terjemahan.
---

# AccessibilityService + overlay + ML Kit — pola

Verifikasi detail API terhadap dokumentasi resmi Android untuk compileSdk yang dipakai.

## 1. Window overlay tanpa izin overlay

```kotlin
val wm = getSystemService(WINDOW_SERVICE) as WindowManager

val bubbleParams = WindowManager.LayoutParams(
    size, size,
    WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY,
    WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or
        WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS,
    PixelFormat.TRANSLUCENT
).apply { gravity = Gravity.TOP or Gravity.START }

val overlayParams = WindowManager.LayoutParams(
    MATCH_PARENT, MATCH_PARENT,
    WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY,
    WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or
        WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN or
        WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS,
    PixelFormat.TRANSLUCENT
).apply {
    if (Build.VERSION.SDK_INT >= 28) layoutInDisplayCutoutMode =
        WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES
}
```
- `removeView` di `onUnbind()`/`onDestroy()`; cek `isAttachedToWindow` sebelum add/remove.
- Setelah overlay ter-attach, ambil `getLocationOnScreen()` sekali dan kurangkan dari bounds node.

## 2. Event dinamis

```kotlin
private fun subscribe(active: Boolean) {
    serviceInfo = serviceInfo.apply {
        eventTypes = if (active)
            AccessibilityEvent.TYPE_VIEW_SCROLLED or
            AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED or
            AccessibilityEvent.TYPE_WINDOWS_CHANGED
        else 0
    }
}
```
Panggil `subscribe(false)` di `onServiceConnected()`.

## 3. Membaca teks yang terlihat

```kotlin
fun collect(node: AccessibilityNodeInfo?, out: MutableList<TextBlock>, screen: Rect, depth: Int = 0) {
    if (node == null || depth > 40 || out.size >= 150 || !node.isVisibleToUser || node.isPassword) return
    val text = node.text
    if (!text.isNullOrBlank() && node.childCount == 0) {
        val r = Rect().also(node::getBoundsInScreen)
        if (r.width() > 0 && r.height() > 0 && Rect.intersects(r, screen)) out += TextBlock(text.toString(), r)
    }
    for (i in 0 until node.childCount) collect(node.getChild(i), out, screen, depth + 1)
}
```
- Root dari `windows` (butuh `flagRetrieveInteractiveWindows`), ambil `TYPE_APPLICATION`, lewati paket sendiri; fallback `rootInActiveWindow`.
- Jangan simpan node lintas event. `recycle()` deprecated sejak API 33.

## 4. TextFilter (Kotlin murni)

Lewati: kosong, < 2 huruf, hanya angka/simbol/harga/tanggal, URL, email, hanya emoji, dan teks yang kemungkinan sudah Indonesia (proporsi kata umum: yang, dan, di, ke, dari, untuk, dengan, ini, itu, tidak). Kunci cache: trim + collapse whitespace.

## 5. ML Kit Translation

```kotlin
private val translator = Translation.getClient(
    TranslatorOptions.Builder()
        .setSourceLanguage(TranslateLanguage.ENGLISH)
        .setTargetLanguage(TranslateLanguage.INDONESIAN)
        .build()
)
suspend fun ensureModel(wifiOnly: Boolean) = translator.downloadModelIfNeeded(
    DownloadConditions.Builder().apply { if (wifiOnly) requireWifi() }.build()
).await()
suspend fun translate(s: String): String = translator.translate(s).await()
```
- Status model sebagai `StateFlow` untuk halaman pengaturan.
- Paralel dengan `Semaphore(4)`; render progresif (cache hit langsung, sisanya `invalidate()` per hasil).
- `translator.close()` di `onDestroy()`.

## 6. Menggambar & auto-fit

- Satu `TextPaint`, `StaticLayout.Builder.obtain(...)`.
- TextFitter: mulai dari tinggi bounds × 0.8, turunkan sampai muat atau minimum ≈ 9sp; jika tetap tidak muat, kotak melebar ke bawah.
- Pill: rect membulat semi-opaque di belakang teks. Outline: stroke hitam lalu fill putih.
- Tap overlay: `onTouchEvent` ACTION_UP → tutup. Jangan pakai `FLAG_NOT_TOUCHABLE` pada overlay terjemahan.

## 7. Jebakan

- Android 13+: APK sideload perlu "Allow restricted settings" sebelum toggle Accessibility aktif.
- Service mati setiap APK di-install ulang.
- `onAccessibilityEvent` berjalan di Main; jangan kerja berat di sana.
- Jangan tampilkan overlay di layar kunci atau aplikasi yang dikecualikan.
- Daftar aplikasi terpasang (untuk pengecualian): `<queries><intent><action android:name="android.intent.action.MAIN"/><category android:name="android.intent.category.LAUNCHER"/></intent></queries>` + `packageManager.queryIntentActivities(...)`. Jangan `QUERY_ALL_PACKAGES`.
- Bukti idle: penghitung event dinaikkan di `onAccessibilityEvent`, di-log hanya saat bubble di-tap. Jangan pakai timer untuk logging.
