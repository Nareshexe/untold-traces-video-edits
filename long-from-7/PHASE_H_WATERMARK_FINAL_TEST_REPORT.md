# Phase H Final Watermark Concealment Test Report (`C48` & `C50`)

**Project:** `D:\long-form-7\` (Untold Traces — *கல்லணையின் ரகசியம்! 2000 Years Old Dam That Still Works*)  
**Date:** 2026-12-29  
**Mode:** Short Watermark Concealment Test Only (**STOPPED before full `393.083 s` preview render — awaiting user review**)  
**Deliverables Root:** [watermark_final_test](file:///D:/long-form-7/previews_phase_h/watermark_final_test/)

---

## 1. Executive Summary

To eliminate the visible rectangular plaid blur patches left over textured grass by tightened `delogo` (`50×52` on `C48`, `54×54` on `C50`), three FFmpeg-native alternatives were inspected and tested on `C48` (`48.mp4`, `6.875 s` / `165` frames) and `C50` (`50.mp4`, `6.375 s` / `153` frames):

1. **Bounded Crop / Reframe (`crop=1198:674:0:0` and `crop=1122:631:0:0`) — REJECTED:**
   - `crop=1198:674:0:0` (`+6.4%` zoom) removes the outer Gemini star, **but shifts the inner Flow star (`1134..1186, 574..626`, centered `~1155.5, 604.5`) down-right to `~1211..1267, 613..669`**, exposing it outside the `(1122, 562)` badge over grass/rock.
   - `crop=1122:631:0:0` (`+12.3%` zoom) removes both stars, **but crops Thatha's white veshti lap, crowds the right sluice pier, and places the `(1122, 562)` badge directly over Thatha's elbow/sleeve**.
2. **Star-Shaped `removelogo` Only — IMPROVED BUT SOFT:**
   - Replacing the rectangular `delogo` box with a pixel-exact empirical 4-point star mask (`1,077 px` on `C48`, `1,274 px` on `C50`) eliminates the plaid rectangle and preserves all surrounding grass blades, leaving only a small soft low-contrast smudge inside the star silhouette.
3. **Final Selected FFmpeg-Native Method (`V7`: Empirical Star-Shaped `removelogo` + Rim-Free Y-Channel Frequency-Separated Texture Restoration) — RECOMMENDED:**
   - Keeps **100% original `1280×720` framing** (zero crop, zero zoom, zero badge collision, full scene continuity across `C47 → C48 → C49 → C50 → C51`).
   - Leaves the inner Flow star (`1134..1186, 574..626`) **100% covered** by the stationary `(1122, 562)` Untold Traces badge.
   - Uses FFmpeg-native `removelogo` on the exact concave 4-point star mask for clean local grass color, and re-injects **only the real underlying moving grass-blade luma detail** (`lut2` pre-deblend inside the eroded star interior + `gblur` high-pass + `blend` + `maskedmerge`) so no outer white rim, blur rectangle, smearing, or fake/repeated texture appears.

---

## 2. Exact Inspected Watermark Geometry (`1280×720` Native Source)

Multi-frame inspection of `D:\long-form-7\video\48.mp4` and `D:\long-form-7\video\50.mp4` (`t = 1.0 s, 3.5 s, 6.5 s` + 16-frame temporal averaging) confirmed:

| Clip | Inner Flow Star (Under `(1122, 562)` Badge) | Outer Gemini Star (Exposed Beside Badge) | Grass Surround & Drift Notes |
|---|---|---|---|
| **`C48`** (`48.mp4`, `0.750–7.625 s`) | Very faint translucent 4-pt star (`α ≈ 0.16–0.18`) inside `1122..1198, 562..638` | Translucent white 4-pt star (`center ≈ 1230, 651`, `bbox 1204..1255, 625..678`, `~216` max luma, `α ≈ 0.48–0.55`) | Grass sways gently in breeze (`std = 31.79`); subtle `~1–2 px` edge shift near `t=6.5 s` covered by `1 px` mask margin |
| **`C50`** (`50.mp4`, `0.750–7.125 s`) | Translucent 4-pt star (`center ≈ 1155.5, 604.5`, `α ≈ 0.30–0.34`) inside `1122..1198, 562..638` | Brighter translucent 4-pt star (`center ≈ 1248, 653`, `bbox 1218..1275, 628..681`, `~246` peak luma, `α ≈ 0.65`) | Textured high-contrast grass (`std = 15.96`) beside rock edge; stationary across clip |

---

## 3. FFmpeg-Native `V7` Pipeline Details (Zero Pillow Pipes, `<= 4` Threads)

Persistent PNG masks saved under [masks](file:///D:/long-form-7/previews_phase_h/watermark_final_test/masks/):
- `c48_gemini_bin.png`, `c48_gemini_prealp.png`, `c48_gemini_hpm.png`
- `c50_gemini_bin.png`, `c50_gemini_prealp.png`, `c50_gemini_hpm.png`

Filter stages per clip (executed sequentially in FFmpeg with `-threads 4 -filter_threads 4 -filter_complex_threads 2`):
1. **Exact-Shape Low-Frequency Fill:** `removelogo` using `c{48|50}_gemini_bin.png` (clamped `>= 2 px` from frame edge) produces clean surrounding grass color with zero rectangular box or plaid lines.
2. **Pre-Deblended High-Pass Extraction:** `lut2` (in `gbrp`) gently un-blends the translucent white star inside `c{48|50}_gemini_prealp.png`, merges seamlessly into the `removelogo` base via `maskedmerge` inside the eroded interior (`MinFilter(5)` + `1.2 px` blur) so no outer white star rim leaks into `gblur`.
3. **Y-Only High-Pass Re-Injection:** `gblur` (`sigma=3.0` on `C48`, `sigma=3.6` on `C50`) extracts the real grass-blade luma texture (`hp_gain = 1.6` on `C48`, `2.4` on `C50`), adds it to the clean `removelogo` Y-plane via `blend`, and composites strictly inside `c{48|50}_gemini_hpm.png` via `maskedmerge` before overlaying the `(1122, 562)` badge.

---

## 4. Test Deliverables & Verification Results

All deliverables saved under [previews_phase_h/watermark_final_test/](file:///D:/long-form-7/previews_phase_h/watermark_final_test/):

| File | Spec / Purpose | Verification |
|---|---|---|
| [C48_watermark_final_compare.mp4](file:///D:/long-form-7/previews_phase_h/watermark_final_test/C48_watermark_final_compare.mp4) | `1280×360`, `24 fps`, `165` frames (`6.875 s`) — side-by-side Before (tightened `delogo`) vs. After (`V7`) | `ffprobe` verified; `ffmpeg -f null -` `decode_rc=0` |
| [C50_watermark_final_compare.mp4](file:///D:/long-form-7/previews_phase_h/watermark_final_test/C50_watermark_final_compare.mp4) | `1280×360`, `24 fps`, `153` frames (`6.375 s`) — side-by-side Before (tightened `delogo`) vs. After (`V7`) | `ffprobe` verified; `ffmpeg -f null -` `decode_rc=0` |
| [C48_C50_720p_after_test.mp4](file:///D:/long-form-7/previews_phase_h/watermark_final_test/C48_C50_720p_after_test.mp4) | `1280×720`, `24 fps`, `318` frames (`13.250 s`) — `C48` + `C50` native 720p `V7` test with `(1122, 562)` badge | `ffprobe` verified; `ffmpeg -f null -` `decode_rc=0` |
| [C48_before_after_1x_2x.png](file:///D:/long-form-7/previews_phase_h/watermark_final_test/C48_before_after_1x_2x.png) | Full `1×` normal-view Before/After + `2×` zoom mid (`+2.75 s`) & tail (`+5.50 s`) crops | Visually inspected: zero blur rectangle, zero white rim |
| [C50_before_after_1x_2x.png](file:///D:/long-form-7/previews_phase_h/watermark_final_test/C50_before_after_1x_2x.png) | Full `1×` normal-view Before/After + `2×` zoom mid (`+2.75 s`) & tail (`+5.50 s`) crops | Visually inspected: zero blur rectangle, clean grass texture |
| [C48_C50_methods_matrix_2x.png](file:///D:/long-form-7/previews_phase_h/watermark_final_test/C48_C50_methods_matrix_2x.png) | `2×` zoom comparison across Original, Tightened `delogo`, `Crop1198+Flow`, `removelogo`-only, and Final `V7` | Visually inspected |
| [C48_C50_continuity_check.png](file:///D:/long-form-7/previews_phase_h/watermark_final_test/C48_C50_continuity_check.png) | Scene 17 continuity strip (`C47 → C48 → C49 → C50 → C51`) | Visually inspected: 100% framing & badge continuity preserved |

### Preservation Integrity Check
- **All `59` source clips (`D:\long-form-7\video\1.mp4`–`59.mp4`):** Untouched (`59 / 59` present, zero source edits).
- **`subtitles\master_phase_g.ass`:** Unchanged (`30,209` bytes, SHA-256 prefix `2d024309faa5e569`).
- **`config\edit_timeline.json`:** Unchanged (`191,090` bytes, SHA-256 prefix `04532d60af5dab18`).
- **`previews_phase_g\kallanai_editorial_preview_360p24.mp4`:** Unchanged (`43,309,488` bytes, SHA-256 prefix `7d8125d007db030a`).
- **Existing Phase H test outputs (`test1_watermarks`–`test5_endscreen`):** Unchanged.

---

**STOPPED as instructed. Waiting for your review of `previews_phase_h\watermark_final_test\` and explicit approval before rendering `previews_phase_h\kallanai_phase_h_full_preview_360p24.mp4`.**
