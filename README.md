<h1 align="center">Houdini Apprentice 20 - Procedural VFX Toolkit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2ea44f?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Houdini Apprentice 20 - node based VFX, procedural modeling, free learning license, Solaris rendering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Houdini Apprentice 20 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Start the Installer</h2>

<p align="center">
  <a href="https://k4renvu.github.io/houdini-apprentice-20/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a rewritten Karma CPU denoiser that resolves preview renders in the Render View at roughly half the previous memory footprint.
* Improved the SOP import path in Solaris so USD layers authored from Geometry context keep primitive attributes and primvars intact.
* Fixed a crash in the Vellum Solver when a cloth object referenced a deforming collision surface with animated rest geometry.
* Removed the legacy Fur procedural shelf tools; the Hair and Groom tools under the Hair Utils shelf now replace them.
* Updated the bundled Python to 3.11 and rebuilt the hou module, which changes the search path for third-party packages under $HOUDINI_USER_PREFS_DIR.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 20.0.590 | 2026-02-17 | Karma CPU denoiser, USD attribute fixes, Python 3.11 |
| 20.0.547 | 2026-01-22 | Vellum collision fix, Hair Utils shelf, viewport selection |
| 20.0.506 | 2025-12-09 | Solaris render delegate updates, PDG cache path rewrite |
| 20.0.463 | 2025-11-14 | MPlay color management, loop selection fixes, minor UI polish |
| 20.0.421 | 2025-10-21 | Apprentice launch release, new Houdini Engine plugin build |

## Core features

* Builds procedural geometry and effects through a node graph in the Network Editor.
* Ships the Solaris context for USD based scene assembly and layout.
* Includes Karma and Mantra renderers for Apprentice licensed renders.
* Provides Vellum, Pyro, FLIP, and RBD simulation toolkits in the standard shelf sets.
* Uses PDG graphs to distribute and cache tasks across local processor cores.
* Supports VEX, Python, and HScript scripting across parameters and operators.
* Encodes Apprentice renders with the limited resolution and watermark terms of the license.
* Exports geometry and caches to Alembic, FBX, OBJ, and USD file formats.

## Migration from previous versions

Version 20 changes the preferences location to a new folder under the user documents directory, and the bundled Python moves from 3.9 to 3.11. Scene files saved in version 19 open without conversion, but shelf tools that call out to external Python 3.9 packages will need those packages reinstalled. The legacy Fur shelf and the older hair workflow nodes have been retired, so assets built around them should be rebuilt with the Hair Utils tools.
​
Before upgrading on Windows, copy your existing preferences folder to a backup location outside the SideFX directory tree. After launching version 20 for the first time, use the preference import option in the Edit menu to pull supported settings forward, then reinstall any third-party Python packages into the new 3.11 site-packages path and recheck your custom shelf tools.

## FAQ

### Can I open Houdini Apprentice 20 files in the commercial edition?
​
Yes. Hip files and USD layers written by Apprentice open in the full edition, though anything rendered or cached under the Apprentice license keeps its watermark and resolution limits.

### How does the Apprentice render license restrict output?

Apprentice renders are capped at a fixed resolution and carry a watermark. Output cannot be used for commercial work, and the license terms apply to both Karma and Mantra renders.

### Which render delegate is default in Solaris after this release?

Karma CPU is now the default delegate for new Solaris stages. Existing stages keep whatever delegate was saved in the stage metadata until you change it manually.

### Do PDG caches created in version 19 still work?

Cached results from version 19 PDG graphs remain readable, but the new cache path layout means regenerated work items write to a different folder, so old caches do not get reused automatically.

## Notes

Houdini, Houdini Apprentice, Solaris, Karma, Mantra, Vellum, and SideFX are trademarks of SideFX Software. This page describes the Apprentice edition for Windows and is not an official SideFX publication. License terms and available features are set by SideFX and may change between releases.

<!-- m:b25f05e1c5 -->

