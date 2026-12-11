# DLSS5-preconfigured (RenoDX DLSS 5 + 310.9.16 Compat Pack)

Pre-configured **ReShade (Full Add-on Support) + RenoDX DLSS 5 (`renodx-dlss5.addon64`) + `nvngx_dlssnr.dll` (`310.9.16` `compat-fp16`) + `ReShade.ini`** drop-in pack.

Works across **RTX 20, 30, 40, and 50 series GPUs** (uses the `compat-fp16` `310.9.16` build so RTX 20/30/40 run without `0xBAD00001`).

---

## Quick Install (Recommended)

> **Important:** Download the complete `.zip` from **[Releases](https://github.com/eziogg/DLSS5-preconfigured/releases)**. (`nvngx_dlssnr.dll` is ~263 MiB and cannot be hosted in the main repo file tree).

1. Download **`dlss5_preconfigured.zip`** from **[Releases](https://github.com/eziogg/DLSS5-preconfigured/releases)**.
2. Extract all 4 files next to your **build's `.exe`** (inside `bin\` if your build has one, or right beside `larp.exe` / `darner.exe` / `vodka` / your game `.exe` — **not** next to `game_scarlett_master.exe`):
   ```text
   <BuildExeOrBinFolder>\
   ├── dxgi.dll                  (ReShade w/ Full Add-on Support)
   ├── nvngx_dlssnr.dll          (310.9.16 compat-fp16 for RTX 20/30/40/50)
   ├── renodx-dlss5.addon64      (RenoDX DLSS 5 Add-on)
   └── ReShade.ini               (Pre-tuned preset)
   ```
3. **If you already have OptiScaler as `dxgi.dll` (e.g., `XeMFG-on-larp`):**
   * Before extracting this pack, rename your **existing OptiScaler `dxgi.dll` to `version.dll`** (keep `OptiScaler.ini` named `OptiScaler.ini`).
   * Then drop all 4 files from this pack in normally so ReShade (`dxgi.dll`) and OptiScaler (`version.dll`) load together cleanly.
4. Launch the game and press **`Home`** to open the ReShade / RenoDX DLSS 5 menu.

---

## Included Preset Details (2-Pass Tuned)
`ReShade.ini` comes pre-configured with a **2-Pass Pre-SR** preset balanced for visuals and FPS:
* **Hook Point:** `1` (**Render / Pre-SR**) + **Detail Stability:** `2` (**Always**, prevents foliage shimmer)
* **Passes & Scale:** `NRPasses = 2` at **`NRResolutionScale = 0.67`** (67% scale cuts 2-pass GPU cost dramatically)
* **Pass 1 (`NRStyle = 2` / Cinematic):** Intensity `1.0`, Structure `0.75`, Local Tone `0.30`, Skin `0.38` (`AutoMask` + `SkinIndependent` ON)
* **Pass 2 (`NRStyle = 0` / Default):** Intensity `1.0`, Structure `0.65`, Local Tone `0.30`, Skin `0.25` (`AutoMask` ON)
* **Hotkeys:** **`Home`** opens the menu | **`F6`** toggles DLSS 5 on/off in real time.

### GPU Tips
* **RTX 20 / 30 Series:** Works out of the box with the included `0.67` scale 2-Pass setup. If you want extra FPS on heavy games or 20-series cards, drop **`NRPasses` to `1`** or lower **`NRResolutionScale` to `0.50`**.
* **RTX 40 Series:** Runs noticeably lighter (~40% faster than older `310.8.x` builds); still uses the included `compat-fp16` `310.9.16` DLL.
* **RTX 50 Series:** Works out of the box, or you can swap in NVIDIA's stock RTX 50 signed DLL for native hardware FP8/FP4.

---

## Option 2: DIY From Official Sources
Prefer downloading every piece from upstream? Grab:
1. **ReShade (with Full Add-on Support):** [reshade.me](https://reshade.me)
2. **RenoDX DLSS 5 (`10.8.0`):** [RankFTW/rhi-repo (`renodx-dlss5-10.8.0`)](https://github.com/RankFTW/rhi-repo/releases/tag/renodx-dlss5-10.8.0)
3. **`nvngx_dlssnr.dll` (`310.9.16`):** [RankFTW/rhi-repo (`dlssnr-310.9.16`)](https://github.com/RankFTW/rhi-repo/releases/tag/dlssnr-310.9.16) — download `nvngx_dlssnr_310.9.16.zip` (not `-nvidia.zip` unless on RTX 50), or build from NVIDIA's DLL using [clshortfuse/openNR](https://github.com/clshortfuse/openNR).

if `renodx-dlss5.addon64` doesn't hook DLSS early enough on `version.dll`, add `LoadFromDllMain=renodx-dlss5.addon64` under `[ADDON]` in `ReShade.ini`).
