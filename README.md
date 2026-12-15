<h1 align="center">Iclone 8 Pipeline - Avatar and Motion Export Bridge for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-166534?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Iclone 8 Pipeline - avatar asset streaming, motion capture export, Unreal Engine transfer, FBX pipeline</i></p>

<p align="center"><img src="./assets/cover.png" alt="Iclone 8 Pipeline on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Quick Setup for Windows</h2>

<p align="center">
  <a href="https://clientnetpatch72.github.io/iclone-8-pipeline/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release
​
* Added a live link sender for Unreal Engine 5.4 that streams facial expression tracks at 60 fps without a manual re-import.
* Fixed a bug where exporting a single take via "Export Motion" trimmed the final two frames and shifted root motion by one frame.
* Improved asset transfer throughput by batching morph target submeshes during the Unreal bridge push, cutting large avatar transfers by roughly 40 percent.
* Changed the output naming default to `<AvatarName>_<TakeName>_<FPS>`, which removes the timestamp suffix from exported FBX files.
* Bumped the bundled FBX export module to version 2026.1 and updated the Unreal Python bridge script to 5.4 API signatures.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-03-18 | Live link sender, batched morph transfer, export naming change |
| 2026.2 | 2026-01-27 | Root motion fix, FBX 2026.0 module, Unreal 5.4 preview bridge |
| 2026.1 | 2025-11-12 | Take list filtering, retarget presets, faster skeleton validation |
| 2025.4 | 2025-09-30 | Face track export, batch take export, bridge status panel |
| 2025.3 | 2025-08-05 | Morph target sync fix, 4K texture pack option, log export |

## Core features

* Streams avatar geometry, skeletons, and morph targets from Iclone 8 into Unreal Engine through a dedicated bridge panel.
* Exports motion capture takes to FBX with configurable frame rate, root motion handling, and bone rename mapping.
* Keeps facial expression and lip-sync tracks attached to the take during export so they arrive in Unreal as animation curves.
* Maps Iclone bone names to Unreal mannequin and custom skeleton naming through editable retarget presets.
* Supports batch export of multiple takes in one pass with per-take naming and destination folder rules.
* Validates skeletons and morph targets before transfer and reports mismatches in the bridge status panel.
* Writes a per-session log file for troubleshooting transfer and export failures on Windows.

## Migration from previous versions

Version 2026.3 changes how exported files are named and where the bridge stores its retarget presets. The timestamp suffix is gone from FBX and avatar output names, and retarget presets moved from `Documents\Iclone8Pipeline\presets.ini` to `%APPDATA%\Iclone8Pipeline\presets\`. Projects that relied on the old naming pattern in batch scripts will need their file matching updated.

To upgrade, close both Iclone 8 and Unreal Engine, then run the 2026.3 installer over the existing install. Before launching the new build, copy your old `presets.ini` into the new `presets` folder so bone mappings carry over, then open the bridge panel and confirm each preset loads. Back up your project `.iProject` files first, since the new build rewrites the embedded bridge settings on first save.
​
## FAQ

### Does the bridge work with Unreal Engine 5.4 only?

No. The 2026.3 live link sender targets Unreal Engine 5.4, but the standard batch transfer path still works with 5.1 through 5.3 using the bundled Python bridge script.

### Can I export takes without opening Unreal Engine?

Yes. Motion export to FBX runs entirely inside Iclone 8 Pipeline and does not require an Unreal session. Only the avatar streaming and live link features need Unreal Engine running.

### What happens to morph targets that Unreal does not recognize?

The bridge status panel lists unmatched morph targets before the transfer starts. You can map them to existing Unreal morph targets in the retarget preset or leave them skipped for that session.

### Where does the exported FBX land by default?

Exports go to the destination folder set in the bridge panel, which defaults to `Documents\Iclone8Pipeline\Export` on first launch. The path is stored per project once you change it.

## Notes

Iclone is a trademark of Reallusion Inc. Unreal Engine is a trademark of Epic Games, Inc. Iclone 8 Pipeline is an independent tool and is not affiliated with, endorsed by, or sponsored by Reallusion or Epic Games. Feature availability may differ between Unreal Engine releases and Iclone 8 updates.

<!-- m:7587803cfc -->

