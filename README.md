# Custom-Rife-4.26
Rife 4.26
# NeoRTX RIFE v4.26 — Cadence-Aware 48fps Anime Pipeline (75W 6GB GPU Edition)

A real-time VapourSynth (`vs-mlrt` TensorRT + `akarin`) 2x frame interpolation script engineered specifically to run **23.976 fps -> 47.952 fps** anime with **0 dropped frames** on a **75W 6GB RTX 3060 Laptop**—even alongside heavy `mpv` Anime4K shaders (`Restore_CNN_L`, `Clamp_Highlights`, `CAS`).

Instead of blindly interpolating every frame at `t=0.5`, this script detects anime's underlying drawing cadence (**1s, 2s, 3s, 4s holds, camera pans, orbital rotations, and dramatic Tsuke-pans**) and routes each frame through a closed-form MP/s budget governor.

---

## Key Features

* **Dual-Lane TensorRT Architecture:**
  * **Main Lane (`1080p`):** Handles true `1s` high-motion sakuga at full resolution (`1920x1080`).
  * **Static / Pan Lane (`832p` -> `1080p`):** Reconstructs multi-frame fractional timesteps (`1/4, 2/4, 3/4` on `2s`; `1/6..5/6` on `3s`/`4s`) at `1472x832` with min/max-clamped luma edge recovery (`StaticEdgeSharpen = 0.10`) so lineart matches native `1080p` frames without double sharpening.
* **4D-Cinema Tsuke-Pan Parallax (`TsukeParallax = True`):** Detects dramatic whip-and-ease camera pans and preserves sawtooth anchor parallax instead of flattening them into linear scrolls.
* **Bridge4s Hold Promotion:** Promotes eligible 4-frame holds to smooth early interpolation (`F(5)`) instead of leaving a 4-slot freeze.
* **6GB VRAM & WDDM Stability Tuning:** Serialized single CUDA streams (`MainNumStreams = 1`, `StaticNumStreams = 1`), CUDA Graphs enabled, and `256 MB` TensorRT workspace prevent Optimus/WDDM stalls on 6GB mobile cards.
* **Scene-Cut & Inertia Protection:** Combines `misc.SCDetect` with multi-frame motion inertia (`PrevMot` / `NextMot`) and orbit-cut ceilings so rapid cuts never morph.
* **Fuzz-Tested RPN State Machine:** All 71 `akarin` RPN expressions verified stack-balanced with zero schedule overlaps across 140 synthetic clean/noisy cadence streams.

---

## Tested Hardware & Sweet Spot

* **Tested GPU:** NVIDIA RTX 3060 Laptop GPU (6GB VRAM, 75W TGP, Windows 11, D3D11 `gpu-next`)
* **Optimal Input:** `1920x1080` (16:9) anime at `23.976 fps` (`24000/1001`) -> `47.952 fps`
* **Letterboxed Movies (`1920x800`) / High-FPS (`29.97 fps`):** Because `832` only caps heights above `832px`, `1920x800` cinema rips bypass downscaling and run at `57.5 MP/s`. For `1920x800` or `29.97 fps` sources, set `StaticRifeMaxH = 704` (or `0` for auto-budget).

---

## Requirements

1. **VapourSynth** (R65+ recommended)
2. **Plugins:**
   * [`vs-mlrt`](https://github.com) (TensorRT backend + RIFE `v4.26` model)
   * [`akarin`](https://github.com) (`Expr`, `PropExpr`, `Select`)
   * `misc.SCDetect` (optional, recommended for structural cut detection)
3. **Player:** `mpv` with VapourSynth support enabled

---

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
