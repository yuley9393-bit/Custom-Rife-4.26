# NeoRTX / VapourSynth RIFE 4.26 — Zero-GIL Anime 2x (`24 → 48 fps`)

Real-time, zero-GIL VapourSynth `2x` anime frame interpolation for **mpv** (`vo=gpu-next`) using **vsmlrt TensorRT (`RIFEMerge`, RIFE v4.26)** and **Akarin** expressions.

Tuned for **0-drop playback on 6 GB laptop GPUs** (tested on **RTX 3060 Laptop 75W** + **i7-11800H**, alongside `Anime4K`).

---

## Architecture Overview

Every decision runs fully inside VapourSynth's C++ graph (`akarin.PropExpr`, `akarin.Expr`, `akarin.Select`, `std.PlaneStats`)—**no Python `FrameEval` callbacks during playback**.

### Dual-Lane Inference
1. **Main Lane (`1080p`, `t = 0.5`) — `RIFEMerge(426)`** *(fallback: `RIFE(multi=2)`)*
   - Handles full-rate `1s` animation (`frame n → n+1`) on an aspect-fitted `mod64` RGBH canvas with Spline36 resizing.
2. **Static / Cadence Lane (`832p`, variable `t`) — `RIFEMerge(426)`**
   - Handles anime `2s` (`2`-holds), `3s` (`3`-holds), `4s`-bridged holds, orbit steps, mixed-cadence **Tsuke pans**, and `PanRouteTo832p` pan holds.
   - Uses Catmull-Rom down/up-scaling plus mild edge luma recovery (`StaticEdgeSharpen = 0.10`).

---

## Cadence Schedules & Split Knobs

Cadence behavior is controlled explicitly with zero hidden profile coupling:

| Knob | Options | Default | Schedule / Behavior |
| :--- | :--- | :--- | :--- |
| `Static2s` | `"full" \| "balanced" \| "half" \| "off"` | `"full"` | `full` = 3 merges/draw (`0.25, 0.5, 0.75`) |
| `Static3s` | `"F5" \| "R4" \| "H2" \| "off"` | `"F5"` | `F5` = 5 merges/draw (`1/6, 2/6, 0.5, 4/6, 5/6`); `R4` = 4 steady (`0.2, 0.4, 0.6, 0.8`) |
| `TsukeMode` | `"S4" \| "F5"` | `"S4"` | `S4` = 4 merges/draw (`[0, 0.5(+1), 0, 0.25(+2), 0.5(+1), 0.75(+1)]`) |

- **`TsukeParallax = True`**: keeps `clipa = s0_2x` on Tsuke-pan runs to preserve sawtooth whip-and-ease timing (`False` = linear scroll).
- **Priority-Encoded Masks**: `RifeMergeMaskIdx` uses strict `? :` priority (`R3_2 > R3_0 > R2_1 > R2_0`) so overlapping predicates never collide.

---

## GPU Budget Governor (6 GB VRAM / 0-Drop Tuning)

With `StaticRifeMaxH = 832` (`1472×832`, `1.225 MP` padded):
- `F(5)` = `48.9 MP/s`
- `F(3)` = `44.0 MP/s`
- `R(4)` / `S(4)` = `39.2 MP/s`

Setting **`GpuBudgetMPs = 48.0`** (`BudgetHeadroom = 0.98` → **`47.0 MP/s` ceiling**) activates `Budget3sGuard`:
- **Tsuke pans** → `S(4)` (`39.2 MP/s`)
- **Localized `3s` motion** → `R(4)` (`39.2 MP/s`)
- **Plain `Pan3`** → `1/duty` `F(5)` + `R(4)` (`44.0 MP/s` at `1/2` duty)
- **`2s` holds** → full `F(3)` (`44.0 MP/s`)

Both duty cycles are **phase-aligned** rather than raw frame-modulo:
- `3s` keep-`F` triggers only on `R3_0` (`floor(N/3) % duty == 0`), inherited by `R3_1` / `R3_2`.
- `2s` hit (`Budget2sGuard`) triggers on `z.R2_0 * (floor(N/2) % duty == 0)`, inherited by `R2_1`.

---

## Artifact & Lineart Protection

- **Per-Lane Retargeted `StaticLock` (`StaticLockMode = "both"`, `StaticLockChroma = True`)**
  - Protects stationary ink (`|y_a - y_b| <= 3.5` and 3×3 edge contrast `> 12.0`, auto-scaled for 8-bit/10-bit) and locks `U/V` chroma under the same mask.
  - Applied **per-lane before the mux**: the main lane checks `(n, n+1)` against `src_2x`, while the static lane checks the exact retargeted `(RifeMergeAOft, RifeMergeBOft)` pair against the `AOft` anchor **before** building shifted `merge_prev`/`merge_next` clips—so held cels never freeze moving inbetweens.
- **Fused `LimbRestrain = 0.50`**
  - Smoothsteps `t` on fast localized limb motion via an `1/8`-resolution luma proxy (`RestrainD0 = 16`, `RestrainD1 = 64`), automatically bypassed on pans (`RestrainPanCoverage = 0.25`), `TsukeHold`, `Run3S`, and `Run2S`.
- **Scene Cut & Anti-PingPong Guards**
  - Dual cut protection (`misc.SCDetect(threshold=0.14)` + directional pan-inertia guard) and `AntiPingPong1s` (`SkipStaticRife = True`).

---

## Requirements

- **mpv** (`vo=gpu-next`, VapourSynth filter enabled, e.g. `hwdec=no` or copy-back `hwdec`)
- **VapourSynth** with plugins:
  - `vsmlrt` + **TensorRT (`core.trt` or `core.trt_rtx`)**
  - `akarin` (`core.akarin`)
  - `misc` (`core.misc.SCDetect`, optional but recommended)
- **RIFE v4.26** ONNX/model files installed in your `vsmlrt` models folder (`ModelID = 426`)

---

## Quick Setup

1. Save the `.vpy` script into your portable `mpv` VapourSynth script folder (e.g. `portable_config/vs/`).
2. Add the script to `mpv.conf` (or bind it via a key/profile in `input.conf`):
   ```ini
   vo=gpu-next
   hwdec=no
   vf=vapoursynth="~~/vs/NeoRTX-rife_v4.26-x2-rife_v2.vpy":buffered-frames=4:concurrent-frames=4

## Quick Setup (`mpv.conf`)

Add the script to your `mpv` shaders/scripts folder and load it in an auto-profile for `24fps` anime:

```ini
hwdec=qsv-copy

# 2. Anime4K Modern 1080p (HQ)


# 3. Anti-Drop 48fps -> 60Hz Sphinx Cadence
video-sync=display-resample
video-sync-max-video-change=5
interpolation=yes
interpolation-preserve=yes
tscale=sphinx
tscale-blur=0.6991556596428412
tscale-radius=1.05
tscale-clamp=0.0

# 4. Crisp Anime Scalers + Sigmoid Highlight Protection
scale=lanczos
scale-antiring=0.45
cscale=spline36
cscale-antiring=0.6
dscale=mitchell
sigmoid-upscaling=yes
linear-downscaling=no
correct-downscaling=yes

# 5. D3D11 Flip-Model Presentation & Continuous Queue
d3d11-flip=yes
d3d11-sync-interval=1
d3d11-exclusive-fs=no
d3d11-output-format=rgb10_a2
swapchain-depth=6
zimg-threads=2
vd-lavc-threads=4
cache-pause=no
vd-queue-enable=yes
vd-queue-max-bytes=512MiB
vd-queue-max-samples=48
vd-queue-max-secs=2.0

# 6. Calibrated Windows SDR Brightness + VA 8-bit+FRC Deband & 10-bit Fruit Dither
icc-profile-auto=no
target-colorspace-hint=yes
target-prim=auto
target-trc=auto
target-peak=auto
hdr-compute-peak=no
tone-mapping=spline
tone-mapping-param=default
tone-mapping-max-boost=1.0
inverse-tone-mapping=no
gamut-mapping-mode=perceptual
hdr-peak-percentile=99.95
hdr-peak-decay-rate=20
hdr-contrast-recovery=0.00
deband=yes
deband-iterations=1
deband-threshold=24
deband-range=12
deband-grain=4
dither-depth=10
dither=fruit

*(Note: First launch builds and caches TensorRT `.engine` files in `%LOCALAPPDATA%\vsmlrt_trt_cache`—expect a 30–60 second one-time compile on initial startup.)*

---

## Tuning Knobs (Top of `.vpy`)

* `GpuBudgetMPs = 50.0` / `BudgetHeadroom = 0.98` — Raise or lower based on your GPU's wattage/TGP (`50.0` is calibrated for a 75W RTX 3060 Mobile).
* `StaticProfile = "balanced"` — `"subtle"` | `"balanced"` (recommended) | `"smooth"`.
* `StaticEdgeSharpen = 0.10` — Lineart recovery on `832p -> 1080p` frames (`0.0` to disable; `0.10–0.14` recommended when stacking Anime4K `CAS`).
* `TsukeDebug = False` — Set `True` to display live frame-property diagnostics (`RifePick`, `DDiff`, `PanCov`, `TsukeMix`, etc.) in the top-left corner.

---

## License & Disclaimer

Released under the **MIT License**. Shared **as-is** for fellow laptop GPU anime enthusiasts—no formal support provided, feel free to fork and tune for your own hardware!
