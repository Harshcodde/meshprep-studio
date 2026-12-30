<div align="center">

<img src="assets/meshprep_icon.png" alt="MeshPrep Studio Icon" width="96" height="96" />

# MeshPrep Studio

**Drag-and-Drop 3D Batch Optimizer for Unity, Godot, Unreal Engine, Roblox & 3D Marketplaces**

*Drop raw `.blend`, `.fbx`, `.glb`, or `.obj` files → pick a preset → click **Start** → get clean, game-ready exports automatically.*

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D4?style=flat-square&logo=windows)](#requirements)
[![Blender](https://img.shields.io/badge/Blender-3.x%20%7C%204.x%20%7C%205.x-EA7600?style=flat-square&logo=blender)](#requirements)
[![Download](https://img.shields.io/badge/Download-v1.0.0%20(.exe)-10B981?style=flat-square)](https://github.com/Harshcodde/meshprep-studio/releases/latest)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-EF4444?style=flat-square)](#license)

</div>

> **Also check out [TexPack Studio](https://github.com/Harshcodde/texpack-studio)** ([Free on itch.io](https://harshcodde.itch.io/texpack-studio)) — our free companion PBR texture channel packer (Unreal/Godot ORM, Unity Mask Map & DirectX/OpenGL Normal flip).

---

## App Preview

<div align="center">
  <img src="docs/preview_ui.png" alt="MeshPrep Studio Desktop UI" width="100%" />
</div>

---

## Real Pipeline Results (Before → After + Baked PBR Maps)

<div align="center">
  <img src="docs/preview_results.png" alt="MeshPrep Studio Real Before and After Results" width="100%" />
</div>

---

## Why MeshPrep Studio?

Preparing 3D models for game engines or asset stores manually in Blender is slow and error-prone: pivots float off-center, unapplied rotations break imports, normals flip inside-out, polycounts blow past Roblox's 10,000-triangle cap, and procedural Blender shaders turn solid white outside Blender.

**MeshPrep Studio** fixes all of that in **3 clicks** using your local Blender installation silently in the background — no Blender window pops up, no Python setup required, and **your original files are never modified**.

---

## How It Works (3 Steps)

1. **Choose Target** — Pick a plain-English preset (**Roblox**, **Unity / Godot**, or **Marketplace Pack**).
2. **Add 3D Files** — Drag & drop `.blend`, `.fbx`, `.glb`, or `.obj` files (or entire folders) onto the window.
3. **Click Start** — MeshPrep Studio processes the queue in the background and saves clean outputs to `<input_folder>/GameReady_Export/`.

Need full control? Click **`▸ Advanced Settings`** to customize transforms, normals, stray empty cleanup, `Clear Parent Keep Transform`, `Single Unified FBX Take`, 1K/2K/4K PBR baking, triangle limits, output formats (`.fbx`, `.glb`, `.zip`), custom export directories, and per-file timeouts.

---

## One-Click Target Presets

| Preset | Best For | What It Does Automatically |
| :--- | :--- | :--- |
| **Roblox** | Roblox Studio & Creator Store | Bottom-center pivot, applies rotation & scale, recalculates outside normals, removes stray empties, **auto-decimates meshes over 10,000 triangles**, exports `.fbx` + `.glb`. |
| **Unity / Godot** | Unity, Godot & Unreal Engine | Bottom-center pivot, applies rotation & scale, fixes normals, **preserves animations & NLA strips** with **Single Unified FBX Take** (`-Z Forward / Y Up`), exports `.fbx` + `.glb`. |
| **Marketplace Pack** | Fab, CGTrader, Sketchfab, Unity Asset Store | Full geometry/UV QC check, auto Smart UV Project if missing, **bakes procedural Principled BSDF materials to PBR PNGs** (BaseColor, Roughness, Metallic, Normal with 16px `EXTEND` UV margin), writes `README_QC_Report.txt`, and packages everything into a `.zip`. |

---

## Verified Real-World Benchmarks (Tested on Blender 5.2.1 LTS)

| Test Asset | Preset | Measured Output & Result | Time |
| :--- | :--- | :--- | :--- |
| `SciFi_Crate_Demo.blend` *(22,944 tris, UV-less, 3 procedural mats)* | **Roblox** | Auto-decimated **22,944 → 9,596 tris** (`≤ 10K` cap), stray empty removed, clean `.fbx` + `.glb` | **~7s** |
| `MechKitbashPack_Master.blend` *(74 meshes, 212K tris, 47 animated parts)* | **Unity / Godot** | All 47 animated parts preserved; **3.55 MB** clean Single Unified FBX + **6.16 MB** GLB (frames 1–120 intact) | **7.69s** |
| `MechKitbashPack_Master.blend` *(73 UV-less meshes, 14 procedural PBR mats)* | **Marketplace Pack (2K)** | Auto Smart UV + **56 baked 2048px PBR PNGs** (16px `EXTEND` margin) + `README_QC_Report.txt` + **132.55 MB `.zip`** | **168.59s** |
| Mid-Batch Cancel Safety | Any Preset | Clean process-tree termination — **zero zombie `blender.exe` processes** left in Task Manager | **1.53s** |

---

## Under-the-Hood Highlights

- **100% Native & Lightweight (`~21.3 MB` `.exe`):** Built with CustomTkinter + `tkinterdnd2` (no Electron or heavy browser runtime).
- **Metallic-Safe PBR Baking:** Routes Base Color, Roughness, and Metallic through an `Emission` bake pass so `Metallic = 1.0` metals never bake black, with `16px+ EXTEND` UV gutter padding to prevent dark mipmap seams and preserved glass/LED emission values.
- **Smart Shared-Material Baking:** Materials shared across multi-piece kitbash packs bake once per unique material instead of generating hundreds of duplicate texture sets.
- **Blender 3.x, 4.x & 5.x Compatible:** Runtime operator RNA inspection adapts automatically across Blender versions.
- **Non-Destructive & Crash-Safe:** Never overwrites source files, isolates each asset inside `try/except` with a per-file timeout guard, and terminates cleanly on Cancel or app exit.

---

## Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Blender:** Local installation of **Blender 3.x, 4.x, or 5.x** *(auto-detected automatically on launch — no Python installation required for the `.exe` release!)*

---

## Download & Quick Start

1. Download **`MeshPrepStudio.exe`** (and optional `SciFi_Crate_Demo.blend` test file) from the **[Latest Release (v1.0.0)](https://github.com/Harshcodde/meshprep-studio/releases/latest)**.
2. Double-click **`MeshPrepStudio.exe`** (it automatically finds your local Blender install — no Python required).
3. Drag your 3D models onto the window, pick a target preset, and click **Start**.

---

## Example Output Folder Structure

```text
GameReady_Export/
├── SciFi_Crate_Demo/
│   ├── SciFi_Crate_Demo.fbx
│   ├── SciFi_Crate_Demo.glb
│   ├── README_QC_Report.txt
│   └── textures/
│       ├── SciFi_DarkSteel_BaseColor.png
│       ├── SciFi_DarkSteel_Roughness.png
│       ├── SciFi_DarkSteel_Metallic.png
│       ├── SciFi_DarkSteel_Normal.png
│       └── ...
└── SciFi_Crate_Demo_GameReady.zip
```

---

## License

**Copyright © 2026 Harsh Yadav. All Rights Reserved.**

This software is proprietary. Viewing or downloading this repository or its compiled releases does **not** grant permission to copy, modify, redistribute, resell, or create derivative works from MeshPrep Studio. See [LICENSE](LICENSE) for full terms.
