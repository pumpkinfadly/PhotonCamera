# Merge upstream `ecab71a7f` (11 commit)

**Tanggal:** 2026-11-18
**Commit:** `0acb10329` — merge: upstream main ecab71a7f into personal/optimize
**Range upstream:** `51a38020d..ecab71a7f`

---

## Context

Pengecekan upstream setelah merge sebelumnya (`b26b2ef20` @ `51a38020d`)
menemukan 11 commit baru di `origin/main`. Isi batch:

| Commit | Ringkasan |
|---|---|
| `f3449a1a8` | **Hapus night vision mode** (model TFLite, estimator, tone pipeline) |
| `bb8fbcab3` | VIP purchase requirement + badge untuk tool premium (`showVipBadges` = flavor `google` saja) |
| `b1bfdb99e` | Cache tekstur LUT + optimasi timing render |
| `5d1208541` | Fix: pertahankan isi hardware buffer saat membuat EGLImage |
| `ddc9ea19a` | Tool `tools/dcp_lut` (DCP→DCP LUT/HALD, butuh SDK) |
| `32dd9acfd` | Reorganisasi tombol filter & switch kamera |
| `29e3a6a2b` | Tracking pemakaian LUT + kategori **Frequent** |
| `c2ee0beff` | Redesign look selector + thumbnail preset live (`PresetThumbnailRenderer`, `CameraLookModeRail`, `LookOptionList`) |
| `ecab71a7f` | Fotufilm discrete push/pull stops |
| `b3022908b`, `717140a9d` | bump version |

## Perubahan / resolusi

- Dry-run `git merge-tree` menunjukkan **1 file konflik**:
  `ui/settings/FilterManagementScreen.kt`.
- Konflik aktual hanya blok import (HEAD menambah `GalleryManager`, upstream
  menambah `frequentLuts`). Diselesaikan dengan **mempertahankan keduanya**.
- Semua perubahan upstream lain ter-auto-merge, termasuk file yang kita ubah:
  `CameraScreen.kt`, `Camera2Controller.kt`, `CameraViewModel.kt`,
  `ZoomControlBar(.Verticel).kt`, `UserPreferences.kt`, `strings.xml`.
- Verifikasi fitur personal pasca-merge (grep + build):
  - `disableAllEffects()` + wiring `CameraTopBar`/`VideoTopBar` — utuh.
  - Video logical session (`createOutputConfiguration(..., bindPhysical = false)`)
    + `TELEMETRY_UPDATE_INTERVAL_MS` — utuh.
  - Short-circuit recording pada 3 helper transisi lensa/zoom — utuh.
  - `pendingPhysicalZoomRestart` / `resolveZoomRequestCharacteristics` — utuh.
  - `allZoomStops` per-lens paired stops + `zoomDisplayModeMigratedV2` — utuh.
  - Preview grid LUT Management (`previewMode`, `LutPreviewCard`) — utuh,
    koeksis dengan kategori Frequent baru upstream.
  - Film Library → LUT (`FilmLutFactory`, `createFilmLutFromFilm`) — utuh.
- Version tergeser upstream: versionCode **168**, versionName **1.28.7.1**.

## Dampak

- Build `assembleDefaultRelease` **SUCCESS** (3m 48s, 36 task dieksekusi).
- APK release: **60.43 MB** (sebelumnya 63.4 MB — sebagian karena penghapusan
  aset night vision + R8/resource shrink pada kode baru).
- Build personal kini punya: look selector baru + thumbnail live, kategori
  Frequent, cache tekstur LUT lebih cepat, fix EGLImage hardware buffer.

## Risiko & batasan

- **Night vision hilang di kedua build** (upstream menghapusnya). Fitur yang
  sempat diuji di APK upstream sudah tidak ada — bukan regresi merge.
- Redesign `LutSelector`/`CameraScreen` mengubah alur UX look selector; perilaku
  `FilterManagementScreen` lama tetap, tapi perlu uji visual di perangkat
  (belum dilakukan — sesuai permintaan user: build tanpa install).
- VIP badge/gating tidak aktif di flavor `default` (`showVipBadges` hanya
  `google`), jadi tidak memengaruhi APK personal.
- `tools/dcp_lut` butuh SDK DCP eksternal — tidak dipakai runtime, tidak
  memengaruhi build aplikasi.
- Perangkat belum di-install ulang; verifikasi UI/regresi menyusul.

## Yang sengaja dilewati

- Worktree `PhotonCamera-upstream` (`upstream-build`) masih di `51a38020d`;
  rebuild APK upstream untuk perbandingan belum dilakukan (menunggu permintaan).
- Sinkronisasi `dist/` APK upstream belum diperbarui.
