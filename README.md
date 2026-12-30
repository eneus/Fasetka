<p align="center">
  <img src="img/fasetka-256.png" width="96" height="96" alt="Fasetka" />
</p>

<h1 align="center">Fasetka</h1>

<p align="center">
  <strong>A simple, lightweight 3D file viewer for Linux, Windows and macOS.</strong><br />
  Open an STL, OBJ, glTF, 3MF, STEP, SolidWorks part, AutoCAD drawing or one of dozens of other formats,
  turn it around, measure its size and see what is inside the file. Nothing to set up, nothing to edit, nothing sent anywhere.
</p>

<div align="center">

[![Download for Windows][badge-windows]][latest]
[![Download for macOS][badge-macos]][latest]
[![Download for Linux][badge-linux]][latest]
[![Linux repository][badge-repo]][install-web]

</div>

<p align="center">
  <a href="https://fasetka.com/">Website</a> ·
  <a href="https://github.com/eneus/Fasetka/releases/latest">Download</a> ·
  <a href="https://fasetka.com/install.html">Install</a> ·
  <a href="docs/viewer-window.en.md">Manual</a> (<a href="docs/viewer-window.md">UA</a>) ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/eneus/Fasetka/issues">Report a bug</a>
</p>

<p align="center">
  <a href="https://github.com/eneus/Fasetka/releases/latest"><img src="https://img.shields.io/github/v/release/eneus/Fasetka?label=release" alt="Latest release" /></a>
  <a href="https://github.com/eneus/Fasetka/releases"><img src="https://img.shields.io/github/downloads/eneus/Fasetka/total" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/UI-18%20languages-0057B7" alt="Interface in 18 languages" />
  <img src="https://img.shields.io/badge/price-free-67ac09" alt="Free" />
</p>

![Fasetka with an STL motor part open: the file list on the left, the model with X and Z grids and the view cube in the middle, size, triangles, units and display settings on the right, Glass style](img/glass-light.webp)

<table>
  <tr>
    <td width="33%"><img src="img/dark.webp" alt="Dark theme" /></td>
    <td width="33%"><img src="img/step-surfaces.webp" alt="A STEP model with its faces shown separately" /></td>
    <td width="33%"><img src="img/ifc.webp" alt="An IFC building model" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Dark theme</sub></td>
    <td align="center"><sub>STEP models</sub></td>
    <td align="center"><sub>IFC building models</sub></td>
  </tr>
</table>

This repository is where Fasetka is released and where bugs and ideas are collected. The program's own
code is not published here; what is here is the manual, the changelog, the interface translations and,
with every release, the source code that the licences of some libraries ask for (see
[Licence](#licence)).

## Download

- **Windows 10/11 x64:** the installer (`…-windows-x64-setup.exe`) or a portable zip.
- **macOS 12 Monterey or newer:** one universal disk image (`…-macos-universal.dmg`) for Intel and Apple
  silicon Macs.
- **Linux:** our apt (Ubuntu, Debian, Mint) or dnf / zypper (Fedora, openSUSE) repository, so Fasetka
  updates with the system, or an AppImage, `.deb`, `.rpm` or `tar.gz`.

All files and their `SHA256SUMS.txt` are on the [latest release][latest]. Step by step, the repository
commands included: [EN](docs/install.en.md) / [UA](docs/install.md), or the [install page][install-web].
The Windows files are not code-signed yet, so SmartScreen may warn: choose **More info**, then **Run anyway**.

Fasetka needs a GPU with Vulkan 1.0 (Linux, Windows), Direct3D 12 (Windows) or Metal (macOS). Without one it
says so in a message instead of failing silently.

## What it does

Fasetka is a viewer: it opens, shows and measures, and never changes your files.

- **Viewing:** orbit, pan and zoom, a view cube, X / Y / Z grids in millimetres, coordinate axes, solid,
  wireframe and x-ray, a floor shadow, perspective or orthographic camera, screenshots.
- **File parameters:** format, size, triangles, vertices, dimensions, volume, units (from the file or chosen
  by you) and the Z- or Y-up axis, plus what the file says about itself: the program that wrote it,
  materials, textures, animation.
- **Formats:** STL, OBJ, glTF / GLB, 3MF, PLY, FBX, STEP / IGES / BREP, Parasolid, VRML, X3D, COLLADA, 3DS,
  USD / USDZ, Rhino 3DM, IFC, JT, 3D XML, Blender, Unity packages, LightWave, LDraw, PDB molecules, G-code
  tool paths and more.
- **Drawings:** AutoCAD DXF and DWG (R14 to 2018) in 2D, with hatches, blocks, dimensions and text.
- **Native CAD files:** SolidWorks parts open in 3D with their exact surfaces, assemblies too when the files of
  their parts are in the same folder; otherwise from the display mesh saved in them.
  Other native files (Inventor, Solid Edge, Fusion, SketchUp, CATIA V5) show the preview picture saved inside.
- **File-manager thumbnails** on Linux ([how to turn on](docs/thumbnails.en.md)).
- **Safer file reading:** heavy format readers run in a separate process, so a broken file cannot take the
  window down.
- **18 interface languages**, Arabic with a mirrored right-to-left layout.

## Bugs and ideas

Please use [issues](https://github.com/eneus/Fasetka/issues). A file that does not open, or opens wrong,
helps most when it comes with the file, or with a small one that shows the same problem. Say which
version (About window, or `fasetka --version`) and which system you use.

## Translations

The interface texts are gettext `.po` files in [language/](language/). To fix a translation or add a
language, copy `language/fasetka.pot` to `<code>.po`, translate it and open a pull request or attach the
file to an issue. You can try it at once without a new version: put the `.po` file in the `language`
folder next to the program, or in your user folder (`~/.local/share/Fasetka/Fasetka/language/` on Linux).
How languages work: [EN](docs/language.en.md) / [UA](docs/language.md).

## Licence

Fasetka is free to download and use. © 2026 Ivan Fesiuk. The program is not open source.

Third-party code and fonts keep their own licences; About → Library licences and THIRD-PARTY-NOTICES.txt
next to the program list them all. Two of them ask for their source code to be offered with the program,
and every release has it as `Fasetka-<version>-third-party-sources.tar.gz`:

- **Open CASCADE Technology** (LGPL 2.1 with the OCCT exception), which the STEP module `fasetka-cad` is
  built on: its full source, and the source of `fasetka-cad` itself, so that you can rebuild the module
  against a modified OpenCASCADE and use it in place of ours.
- **web-ifc** (MPL-2.0), which reads IFC: the source as built, and the one file Fasetka changes.

Fasetka is independent. It is not affiliated with, sponsored by or endorsed by Autodesk, Dassault Systèmes,
Siemens, PTC, Robert McNeel & Associates, the Blender Foundation, Trimble, Pixar or any other vendor whose file
formats it reads. FBX, Inventor, Fusion, SolidWorks, CATIA, JT, Rhino, Blender, SketchUp, USD and the other
product names are trademarks of their respective owners, named only to describe which files Fasetka opens.

[badge-windows]: https://img.shields.io/badge/Windows-Download-0078D6?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yIDJoOS41djkuNUgyek0xMi41IDJIMjJ2OS41aC05LjV6TTIgMTIuNWg5LjVWMjJIMnpNMTIuNSAxMi41SDIyVjIyaC05LjV6Ii8%2BPC9zdmc%2B
[badge-macos]: https://img.shields.io/badge/macOS-Universal-333333?style=for-the-badge&logo=apple&logoColor=white
[badge-linux]: https://img.shields.io/badge/Linux-AppImage_·_deb_·_rpm-E95420?style=for-the-badge&logo=linux&logoColor=white
[badge-repo]: https://img.shields.io/badge/apt_·_dnf_·_zypper-Repository-2EA44F?style=for-the-badge&logo=debian&logoColor=white
[latest]: https://github.com/eneus/Fasetka/releases/latest
[install-web]: https://fasetka.com/install.html
