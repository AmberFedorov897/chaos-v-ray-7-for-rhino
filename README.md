<h1 align="center">Chaos V Ray 7 For Rhino - Rendering Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2563eb?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Chaos V Ray 7 For Rhino - V-Ray rendering, Rhino plugin, physical materials, GPU rendering, architectural visualization</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Chaos V Ray 7 For Rhino on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://amberfedorov897.github.io/chaos-v-ray-7-for-rhino/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a V-Ray Fur modifier panel to the Rhino properties dock with live viewport preview.
* Fixed an issue where the Frame Buffer stopped updating after undoing a material assignment during an interactive render session.
* Improved denoiser startup time on NVIDIA cards by roughly 40 percent on scenes with fewer than 500k polygons.
* Removed the legacy V-Ray 3 material converter from the Materials menu, since all scenes in the 7.x file format are migrated on load.
* Updated the bundled Chaos License Server to 6.1, which fixes network license checkout failures on Windows 11 24H2.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 7.20.02 | 2026-01-14 | Fur modifier panel, undo fix, faster denoiser startup |
| 7.10.01 | 2025-11-03 | Light Cache on GPU, .vrmat export fixes, license server 6.0 |
| 7.00.04 | 2025-08-19 | Rhino 8 support, Scatter tool, new Sun and Sky model |
| 7.00.02 | 2025-07-08 | Crash fix on large block instances, proxy color fix |
| 7.00.01 | 2025-06-24 | First 7.x release, redesigned Frame Buffer, GPU buckets |

## Core features

* Physically based materials built on the Chaos Cosmos library, with drag and drop onto Rhino objects.
* Interactive rendering inside the Rhino viewport, including region render and snapshot compare.
* V-Ray Frame Buffer with exposure, white balance, LUT, and history layers stored per render.
* CPU, CUDA, and OptiX rendering paths selectable per render job in the Render Settings dialog.
* V-Ray Proxy and V-Ray Scene import for heavy geometry, with proxy previews in Rhino shaded views.
* Camera controls for depth of field, lens shift, and exposure tied to named Rhino views.
* Chaos Scatter distribution for grass, foliage, and repeated objects across surfaces.
* Command line render (`-VRayRender`) and batch render queue support for overnight jobs.
​
## Migration from previous versions

The 7.x series changes the scene file format: materials saved as V-Ray 3 or 4 `.vrmat` files are converted when a project opens, and the old material converter dialog is gone. The render settings moved from the old V-Ray options panel into the Rhino `Document Properties > V-Ray` page, so custom quality presets must be re-saved there. Sun and Sky replaced the previous Sky model, and light intensity values from 6.x scenes will read brighter on first open until the legacy sky is re-selected.

Before upgrading, copy your material libraries from `C:\Users\<name>\AppData\Roaming\Chaos\V-Ray\Rhino\materials` to a backup folder. Install 7.x over the existing installation, then open each active project and use `V-Ray > Import Settings` to pull quality and color mapping values from the saved preset files. Confirm the license server version in the Chaos License Server tray app after first launch.

## FAQ

### Do I need a separate Chaos account to run V-Ray 7 in Rhino?
Yes. Rendering checks out a license from the Chaos License Server, which signs in with a Chaos account. The plugin itself installs offline, but the first render requires a connected license seat or a license server reachable on your network.
​
### Can V-Ray 7 for Rhino open scenes saved in V-Ray 6?
Yes. Scenes open and materials convert on load. Sky and light values carry over as legacy values, so check exposure before re-rendering older projects.

### Does V-Ray 7 for Rhino support Rhino 8 on Windows?
Yes. Version 7.00.04 added Rhino 8 support for both the in-viewport renderer and the Frame Buffer window. Rhino 6 is no longer supported in the 7.x line.

### Where do V-Ray render presets and material libraries live on Windows?
Render presets and Document Properties settings are stored per Rhino document, while shared material libraries live under `%APPDATA%\Chaos\V-Ray\Rhino\materials`. Back up that folder before major upgrades.
​
## Notes

V-Ray and Chaos are trademarks of Chaos Software. Rhino and Rhinoceros are trademarks of Robert McNeel & Associates. This page describes the Windows release of the V-Ray 7 plugin for Rhino and is not affiliated with either company. Feature availability can differ between Rhino versions and license types.

<!-- m:1fe60a3435 -->
