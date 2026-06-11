<p align="center">
  <h1 align="center">🔥 Elden Ring Remastered</h1>
</p>
<h3 align="center"><i>An AAA ReShade preset that elevates the Lands Between</i></h3>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.4-blue?style=for-the-badge" alt="Version 0.4"/>
  <img src="https://img.shields.io/badge/ReShade-6.x-green?style=for-the-badge" alt="ReShade 6.x"/>
  <img src="https://img.shields.io/badge/Game-Elden%20Ring-orange?style=for-the-badge" alt="Elden Ring"/>
  <img src="https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=for-the-badge" alt="License"/>
</p>

---

## 📖 About

**Elden Ring Remastered** is a ReShade preset designed to transform Elden Ring's visual experience. The vanilla game lighting, while atmospheric, lacks depth — this preset fixes that with a comprehensive suite of carefully calibrated effects.

> *"This isn't just a reshade, it's a remaster."*

---

## 🎨 Features

<table>
<tr>
<td width="50%">

### 🌍 Global Illumination & RT
- **qUINT RTGI** 💰 — Real-time ray-traced global illumination *(paid shader, see below)*
- **DH Uber RT** — Ambient occlusion & additional GI
- **NGLighting** — 64-frame path tracing with native GI
- **Glamayre Fast Effects** — Fast, efficient fake GI

### 🌫️ Atmospheric Effects
- **Volumetric Fog** — Cinematic volumetric fog
- **Adaptive Fog** — Context-aware depth fog
- **Height Fog** — Altitude-based fog layers
- **Godrays** — Divine light rays (PPFX)

</td>
<td width="50%">

### ✨ Post-Processing
- **Ambient Light** — Adaptive HDR bloom with dirt lens
- **Eye Adaption** — Dynamic exposure adaptation
- **PD80 CBS** — Contrast, saturation & vibrance
- **CAS / DELC Sharpen** — Artifact-free sharpening

### 🖼️ UI Preservation
- **UIAlphaConvert** — HUD gamma protection
- **EldenRingUIComposite** — Preserved native UI rendering
- **DLAA+** — Directional anti-aliasing with text preservation

</td>
</tr>
</table>

---

## 📸 Gallery

<p align="center">
  <i>Click to enlarge • All screenshots are in-game with the v0.4 preset</i>
</p>

<div align="center">

| | |
|:---:|:---:|
| ![RTGI & Volumetric Fog](screenshots/eldenring-rtgi-volumetric.png) | ![Ambient Light & Atmosphere](screenshots/eldenring-ambient-atmos.png) |
| ![Dynamic Lighting](screenshots/eldenring-dynamic-lighting.png) | ![NGLighting Path Tracing](screenshots/eldenring-nglighting.png) |
| ![Cinematic Fog](screenshots/eldenring-cinematic-fog.png) | |

</div>

---

## 📦 Installation

### Prerequisites
- [ReShade](https://reshade.me/) **6.x** with full add-on support
- Elden Ring (Steam version)
- ~100-200 MB of disk space for shaders and textures

### Steps

> ⚠️ **Important:** This preset uses **qUINT RTGI**, a **paid shader** by Pascal Gilcher (Marty McFly). You need to purchase it separately from [Patreon](https://www.patreon.com/mcflypg) or [Gumroad](https://mcflypg.gumroad.com/). Once purchased, place `qUINT_rtgi.fx` in `reshade-shaders/Shaders/qUINT/`.

<details open>
<summary><b>1. Install ReShade</b></summary>
<br>

Run the ReShade installer, select `eldenring.exe`, and choose **DirectX 12**. Install ALL standard shaders.
</details>

<details>
<summary><b>2. Add the RTGI shader (paid)</b></summary>
<br>

This preset requires **qUINT RTGI** — a paid shader that is **not included** in this repository for licensing reasons.

1. Purchase it from [Patreon](https://www.patreon.com/mcflypg) or [Gumroad](https://mcflypg.gumroad.com/)
2. Copy `qUINT_rtgi.fx` and its dependencies into `reshade-shaders/Shaders/qUINT/`
3. Copy `qUINT_common.fxh` into `reshade-shaders/Shaders/`

</details>

<details>
<summary><b>3. Copy the preset files</b></summary>
<br>

```bash
# Clone or download this repo, then copy:
cp -r reshade-shaders/*  "Elden Ring/Game/reshade-shaders/"
cp "Elden Ring remastered v0.4.ini" "Elden Ring/Game/"
```
</details>

<details>
<summary><b>3. Activate in-game</b></summary>
<br>

- Launch Elden Ring
- Press **`Home`** to open ReShade
- Select **`Elden Ring remastered v0.4`** from the list
- ⚠️ On first launch, let the shaders compile (may take 2-3 minutes)

</details>

---

## ⚡ Performance

> 💡 **Tip:** Disable `qUINT_rtgi` and `NGLighting` if playing at 4K on a mid-range GPU.

---

## 🔧 Included Effects (23+ active shaders)

| Category | Shader | Role |
|:---|:---|:---|
| 🖼️ UI | `UIAlphaConvert` | HUD gamma protection |
| 🖼️ UI | `EldenRingUIComposite` | Composite UI rendering |
| 🎯 Motion | `dh_uber_motion` | Motion vectors |
| 🔪 Sharpen | `CAS` | AMD Contrast Adaptive Sharpen |
| 🔪 Sharpen | `qUINT_sharp` | DELC Sharpen |
| 🎨 Color | `PD80_04_CBS` | Contrast / Saturation |
| 💡 GI | `Glamayre_Fast_Effects` | Fake GI + AO + DOF |
| 🌍 RT | `qUINT_rtgi` | RT Global Illumination |
| ☀️ Light | `AmbientLight` | Adaptive HDR bloom |
| 💡 Light | `NGLighting` | Light path tracing |
| 🌫️ Fog | `VolumetricFog` | Volumetric fog |
| 👁️ Eye | `EyeAdaption` | Exposure adaptation |

---

## 📂 Project Structure

```
Elden Ring remastered/
├── Elden Ring remastered v0.4.ini    ← Main preset
├── reshade-shaders/
│   ├── Shaders/                      ← All shaders (.fx)
│   │   ├── qUINT/                    ← qUINT (RTGI, lightroom...)
│   │   ├── FXShaders/                ← FXShaders collection
│   │   ├── DH/                       ← DH Uber RT/Motion
│   │   └── brussell/                 ← EyeAdaption
│   └── Textures/                     ← Textures & LUTs
│       ├── PD80/                     ← PD80 LUTs
│       ├── DH/                       ← DH textures
│       └── ...
└── screenshots/                      ← Screenshots
```

---

## 🙏 Credits

This preset is built on the incredible work of the ReShade community:

| Author | Contributions |
|:---|:---|
| **qUINT** (Pascal Gilcher) | RTGI, Lightroom, Motion Vectors, Sharp |
| **Marty McFly** (Pascal Gilcher) | MXAO, RTGI, SMAA, Launchpad |
| **prod80** (RenoX) | Bloom, Filmic Tonemap, CBS, LUT |
| **NiceGuy** | NGLighting, Lamps |
| **Jakob Wapenhensch** | DH Uber RT, DH Uber Motion |
| **Glamayre** | Fast Effects (Fake GI, AO, DOF) |
| **brussell** | EyeAdaption |
| **FXShaders** | Community shader collection |

---

## 📜 License

This project is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — you are free to share and adapt, but **no commercial use** and you must **credit the authors**.

---

