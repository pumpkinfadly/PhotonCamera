# Merge upstream `7d929e9b2` (131 commit, 1.29.3.1)

**Tanggal:** 2026-12-08
**Commit:** `ee3d4d5ed` — merge: upstream main 7d929e9b2 (1.29.3.1) into personal/optimize
**Range upstream:** `ecab71a7f..7d929e9b2` (571 file, +64.161 / −47.483)

---

## Context

Pengecekan upstream (`cek upstream`) menemukan **131 commit** baru, tag
`1.29.0` … `1.29.3.1`, versionCode **177**, versionName **1.29.3.1**.
Ini batch terbesar sejauh ini: rework pipeline RAW + portrait + UI look.

Fitur utama upstream:
- RAW baru: RAW HDR + color gainmap, RAW preview GPU/hdrnet, tuning profile
  per sensor-size & per-lensa (JSONC), exposure meter baru, ML AE,
  Fast Moments metering, zero shutter lag, ultra high res mode, RAW
  denoise luma/chroma diport ke GLES
- Portrait: depth model import (TFLite) + Apple Depth Pro 2, lens blur
  focal matte, bokeh focus scoring, aperture fisik Xiaomi 14U
- Spektrafilm optical simulation + tuning emulsion; preset/creative look
  state terpadu (`CameraLutLook`)
- UI: blur panel kamera/gallery, quick settings sheet redesign, look
  carousel, edit preview GPU 60fps, color recipe panel baru
- Device: Xiaomi 17 Ultra (optical zoom + high-res RAW), Nikon NEF
- Lain: video torch toggle, video frame snapshot, custom capture
  template/intent, live photo format selection, Spanish + Russian

## Resolusi konflik (9 file)

| File | Resolusi |
|---|---|
| `.gitignore` | gabung `/dist/` + `/tools/dcp_lut/output` |
| `assets/luts/config.json` | ambil kurasi upstream (folder `digital/`+`film/`+`log/`), **semua `isVip` → false** (keputusan personal: LUT gratis), lalu tambah 4 `.cube` kita yang unik (Velvia 50, Tri-X 400, Superia 400, Provia 100F) |
| `assets/luts/portra400.cube`, `gold200.cube` | **dihapus** — duplikat dari `film/Portra400.plut` + `Gold200.plut` upstream; id `film_kodak_portra_400` / `film_kodak_gold_200` tetap ada (seleksi user tidak pecah) |
| `cpp/dng_hdrnet_pgtm_jni.cpp` | ambil versi upstream — fungsi `nativeEvaluateDisplayLinearLumaGrid` (tempat OMP kita) dihapus upstream, pipeline HDRNet pindah |
| `camera/Camera2Controller.kt` | 4 hunk: throttle telemetri kita ditulis ulang di atas arsitektur baru (`updateWhiteBalanceFromPreview`), `createOutputConfiguration(bindPhysical)` dipertahankan (video logical session), `retryPhotoSessionAfterRawFailure` upstream ditambah, guard `VIDEO` + `ultraHighResolutionAttempt` digabung, dedupe publish zoom dipertahankan |
| `ui/camera/CameraScreen.kt` | `effectsActive` diadaptasi ke model baru (`currentLutLook.recipe.toEffectParams()`), `targetLensType` upstream dipertahankan |
| `ui/camera/CameraTopBar.kt` | tombol disable-effects dipindah ke `VideoActionIcon` upstream (satu baris dengan switch kamera + settings) |
| `ui/camera/ZoomControlBarVerticel.kt` | dual readout `x · mm` dipertahankan, pakai formatter bersama `zoomRatioToFocalLength` (helper lokal `zoomRatioToFocalLengthV` dihapus upstream) |
| `ui/settings/FilterManagementScreen.kt` | preview grid dipertahankan, `lazyListState` ganda dibuang (upstream mendefinisikan ulang per-kategori), import `frequentLuts` dibuang (kategori Frequent dihapus upstream), `DIGITAL_LUT_CATEGORY` diimpor |
| `viewmodel/GalleryViewModel.kt` | `snapshotEditRecipe` kita dihapus upstream → prefetch cache `prefetchedLutRecipes` dipindah ke `loadEditLutRecipe` |

## Perbaikan pasca-merge (compile error)

- `CameraViewModel.disableAllEffects()`: `currentLutId`/`activeEffectParams`
  sudah tidak ada → pakai `currentLutLook.value.id`; reset efek di slot
  `"none"` + reload look bila sedang None. `activeEffectParams` pref dihapus
  dari model.
- `CameraScreen.effectsActive`: pakai `currentLutLook.recipe.toEffectParams().isDefault()`.

## Dampak

- `assembleDefaultRelease` **SUCCESS** (3m 20s).
- APK: **70.00 MB** (naik dari 60.43 MB) — model portrait/depth + asset
  pipeline RAW baru.
- Build personal kini membawa seluruh fitur 1.29.3.1 di atas fitur personal.

## Risiko & batasan

- Arsitektur creative-look berubah total (`currentLutLook`), jadi perilaku
  disable-all-effects diuji ulang secara logika, **belum di perangkat**.
- `config.json` dikurasi ulang: LUT lama non-Film (Hasselblad, Ricoh,
  Pentax, Astia, dst.) dihapus upstream; hanya 26 upstream + 4 cube kita.
- Semua LUT Film upstream di-`isVip` false (upstream aslinya VIP) sesuai
  kebijakan personal; badge VIP tetap hanya aktif di flavor `google`.
- Perangkat belum di-install ulang (sesuai permintaan: merge tanpa install).

## Yang sengaja dilewati

- Worktree `PhotonCamera-upstream` (`upstream-build`) masih di `51a38020d`;
  rebuild APK upstream pembanding belum dilakukan.
- `dist/PhotonCamera-upstream-default-release.apk` belum diperbarui.

---

## Revisi 2026-12-09 — catch-up `2f7d3d7b2` (1.29.3.2) + build dua APK

**Commit:** `7fdb820c8` — Merge remote-tracking branch 'origin/main' into personal/optimize

Upstream maju 9 commit (`7d929e9b2..2f7d3d7b2`, versionCode 178 / 1.29.3.2):
exposure bracketing untuk Sabre merge, RAW preview stream auto-select via
GPU benchmark, virtual aperture dial di viewfinder, portrait capture mode
disable via flag, YUV preview renderer unification, static RAW white level,
normalisasi LinearRaw DNG, VIDEO sebelum PHOTO, `bump`.

- Merge **0 konflik**. Build personal `assembleDefaultRelease` SUCCESS
  (4m 43s) → **70.07 MB**.
- Worktree upstream (`upstream-build`) di-reset ke `2f7d3d7b2`, patch
  build-only (suffix `.upstream` + label) diterapkan ulang, build SUCCESS
  (5m 52s) → **70.68 MB**.
- Metadata terverifikasi:
  - personal: `com.hinnka.mycamera` / 178 / `1.29.3.2` / label "Photon Camera"
  - upstream: `com.hinnka.mycamera.upstream` / 178 / `1.29.3.2-upstream` /
    label "Photon Camera Upstream"
- Keduanya disalin ke `dist/`. Belum di-install (menunggu permintaan).

---

## Revisi 2026-12-10 — `3471754a4` (M3 UI + Google LTM dehaze)

**Commit:** `09192810b` — Merge remote-tracking branch 'origin/main' into personal/optimize

Upstream maju 6 commit (`2f7d3d7b2..3471754a4`), **0 konflik**:

- `27a0d2ebe` Material 3 camera UI style + dynamic color — 8 file baru di
  `ui/camera/m3/` (~5.900 baris: `M3CameraScreenContent`, `M3CameraTopBar`,
  `M3CaptureDock`, `M3ZoomControlBar`, `M3LookPanel`, `M3ParameterControls`,
  quick settings sheet) + `UiStyleSetting`/`UiStyleOnboardingScreen`,
  `M3ColorScheme`, `M3DesignTokens`. **Opt-in lewat setting**; legacy
  `CameraScreen` tetap default.
- `5b1e90c7c` focus scale logaritmik + EV step minimum di `ParameterRuler`.
- `0e921efc6` pemilihan/noise profile RAW per-lensa di settings.
- `c9679ebd2` refine layout capture dock.
- `b80feeab2` fix blending highlight Bento + kalibrasi radiometric ratio.
- `3471754a4` Dehaze + DHA support Google LTM (`RawGoogleLtmDehazeGl` baru).

Dampak:
- Personal build SUCCESS (4m 29s) → **70.40 MB**.
- Upstream worktree reset ke `3471754a4` + patch build-only (`.upstream`),
  build SUCCESS setelah retry (daemon Gradle crash sekali di fase R8;
  restart daemon → sukses 1m 26s incremental) → **71.03 MB**.
- Metadata: personal `com.hinnka.mycamera` / 178 / `1.29.3.2`;
  upstream `com.hinnka.mycamera.upstream` / 178 / `1.29.3.2-upstream`.
- Fitur personal tetap di jalur legacy (`CameraScreen` lama): chip zoom
  per-lens, dual mm/x, disable-effects, video logical session, LUT preview
  grid. **M3 UI punya zoom bar sendiri** (`M3ZoomControlBar`) — fitur zoom
  personal belum diport ke sana; legacy tetap default.
- Versi tetap 178 / 1.29.3.2 (upstream tidak bump di batch ini).
- Keduanya disalin ke `dist/`; belum di-install.

---

## Revisi 2026-12-25 — `d44c9fa3e` (1.29.5, 58 commit)

**Commit:** merge `d44c9fa3e` ke `personal/optimize` (lihat `git log`)

Upstream maju 58 commit (`3471754a4..d44c9fa3e`), tag `1.29.4` + `1.29.5`,
versionCode **180** / **1.29.5**. 216 file, +22.567 / −8.519.

**5 konflik, resolusi:**

| File | Resolusi |
|---|---|
| `assets/luts/config.json` | tambah `log_restore_clog3` (C-Log3 Restore) di samping 4 cube kita; semua `isVip` tetap false |
| `MainActivity.kt` | gabung `sampleMedia` (preview grid) + `isCurrentEntry` (upstream) |
| `CameraScreen.kt` | import union: `EffectParams`/`toEffectParams` + `DcpInfo`/`DcpRole` |
| `FilterManagementScreen.kt` | preview grid + `LaunchedEffect(pendingLutImportRequest?.id)` baru upstream (API import berubah dari `pendingLutImportUris` ke request ber-id) |
| `GalleryViewModel.kt` | prefetch cache (`prefetchedLutRecipes`) dipertahankan di `loadEditLutRecipe`; `editLutRecipeSyncMutex` (tak terpakai lagi) dihapus |

**Perubahan upstream besar:**
- RAW: pensiun MGC Spatial merge → **Sabre tunggal** (`4ff81774e`), mode
  RAW processing + Sabre Resolve demosaic + denoise non-destruktif, HNCS
  color calibration, Adobe/Photon Film2 DCP profile, OPPO Master engine,
  XMP tone curves, HDR+ bracket estimation, custom Camera2 session modes,
  scalar gainmap + JPEG 4:4:4
- Gallery: preset di Look tab, LUT recipe sheet, denoise curve editor,
  vignette+bloom, photo resolution settings
- Video: Canon Log 3 + Cinema Gamut; 10-bit HLG ditambah lalu **direvert**
- M3: pill quick settings, corner viewfinder klasik
- Fix: AWB restore validation, lock-screen camera privacy, external LUT
  import intent, Live Photo rotation/audio

**Build:** personal SUCCESS 5m 38s → **74.80 MB** (`com.hinnka.mycamera` /
180 / 1.29.5). Upstream worktree di-reset ke `d44c9fa3e` + patch build-only,
build SUCCESS 4m 36s → **75.42 MB** (`com.hinnka.mycamera.upstream` /
180 / 1.29.5-upstream).

**Icon pembeda (personal saja):** `values/ic_launcher_background.xml`
`#252525` → `#142B29` (teal gelap), dan dua aksen oranye `#FF6B35` di
`drawable/ic_launcher_foreground.xml` → `#2BD9C0` (teal terang). Upstream
tetap abu gelap + oranye. Legacy `.webp` tidak disentuh (tidak dipakai
minSdk 30+; adaptive `mipmap-anydpi-v26` yang aktif).

**Nama pembeda (personal saja):** `app_name` → **"Photon P"** lewat flavor
overlay `app/src/default/res/values*/strings.xml` (base + 13 locale:
`values-de/es/fr/in/ja/ko/pt-rBR/ru/th/zh-rCN/zh-rHK/zh-rTW/b+zh+Hant`).
File main tidak diubah → label upstream tidak terpengaruh dan konflik merge
dihindari. Hanya build flavor `default` (personal); flavor lain tetap
"Photon Camera".

**Label upstream dipendekkan:** overlay worktree `upstream-build`
(`app/src/default/res/values*/strings.xml`, untracked build-only) → **"Photon"**
semua locale, agar tidak terpotong di bawah icon. Rebuild upstream SUCCESS
1m 46s → 75.42 MB, terpasang.
