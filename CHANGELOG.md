# Changelog

Every release has a section here; the release workflow
(`.github/workflows/release.yml`) refuses a tag whose version has no section, and the section becomes
the text of the GitHub release. Format: [Keep a Changelog](https://keepachangelog.com/), versions:
[SemVer](https://semver.org/) — new formats MINOR, fixes PATCH.

## [Unreleased]

## [1.0.0] — 2026-12-13

The first release of Fasetka, a free, light viewer for 3D files.

### Added

- A 3D viewer for Linux, Windows and macOS (universal, macOS 12+): orbit, pan, zoom, view cube, grids,
  axes, solid / wireframe / x-ray, floor shadow, screenshots, light and dark themes, Glass style.
  It only views files and shows their parameters; it never changes them.
- The window has no separate system title bar: the header is the title bar. Its empty parts move the
  window, a double click maximizes it, the edges resize it, and minimize / maximize / close sit at its right
  end (Windows 11 shows its snap layouts over maximize). On macOS the three system buttons sit in the header.
  `--system-titlebar` (or `window.systemTitleBar = true` in settings.txt) brings the system's back.
- Interface in 18 languages: English, Ukrainian, German, French, Spanish, Italian, Portuguese,
  Portuguese (Brazil), Dutch, Polish, Finnish, Swedish, Norwegian, Japanese, Korean, Chinese
  (Simplified), Thai and Arabic. In Arabic the whole interface is mirrored, right to left.
- Safer file opening: every file is read in a separate sandboxed process with restricted rights and
  memory and time limits, so a damaged or malicious file is much less likely to harm the computer.
  While a file is being read (STEP can take seconds), the centre of the window shows a card with the file
  name and a progress bar.
- Built-in formats: STL, OBJ (+ MTL and textures), glTF / GLB, 3MF, PLY, MDD / PC2.
- Format modules: FBX, STEP / IGES / BREP / Parasolid (OpenCASCADE, off by default), VRML / X3D, IDF,
  COLLADA, KMZ, 3DS, AMF, PCD, XYZ, VTK, MagicaVoxel, three.js JSON, Draco, USD / USDZ, Rhino 3DM, IFC, JT,
  3D XML, VDA-FS, Blender, U3D / 3D PDF, Quake II MD2, BVH.
- SolidWorks parts and assemblies (.sldprt, .sldasm) in 3D, from the display mesh SolidWorks saves in the
  file; when a file has none, its preview picture is shown instead. Inventor, Solid Edge, Fusion, SketchUp
  and CATIA V5 files show the preview picture saved inside them.
- DXF drawings in 2D: lines, polylines with arcs, circles, arcs, ellipses, splines, solid hatches (filled)
  and patterned ones (by their outline), blocks, dimensions with their numbers, text (TEXT, MTEXT,
  attributes; Cyrillic from old Windows-1251 files too), from AutoCAD R12 to 2018+, text or binary. A flat
  drawing opens seen from above; colour 7 is dark on the light theme and light on the dark one. ACIS solids
  (3DSOLID) are not read.
- AutoCAD DWG drawings, R14 (1997) to 2018 — the format every AutoCAD since 2018 still saves: the same lines,
  hatches, blocks, dimensions and text as DXF, through the `fasetka-dwg` module (dwgio, MIT). It always
  reads in the separate sandboxed process. Older DWG files and ones saved with a password get a clear message.
- Unity packages (.unitypackage) open like a folder: every 3D model inside (FBX, OBJ, glTF, BLEND… whatever
  this build reads) is listed in the left panel, PgUp / PgDn step through them, and pictures the model names
  are taken from the same package. When the model names no picture, as Asset Store models often do, its
  Unity material (.mat) gives the texture and colour, as in Unity. Scripts, prefabs and scenes are not
  assembled; a package with no models says so.
- LightWave (`.lwo`: LWO2, LWO3, LWOB) with surface colours and UV-mapped pictures; LDraw brick models
  (`.ldr`, `.mpd`, `.dat`) with LDConfig colours and part edges, the LDraw parts library found by itself or
  chosen in the Modules window; PDB molecules (`.pdb`, `.ent`) as balls and bonds in CPK colours; G-code
  tool paths (`.gcode`, `.nc`, `.ngc`, `.tap`…) as lines — a 3D print coloured by height, a mill's cuts and
  rapid moves.
- "Open with" for every format Fasetka reads: the Windows installer and the Store package, the macOS app and
  the Linux packages register them (Linux also knows DXF, DWG, LightWave, LDraw, G-code and Unity packages
  by name). Files other programs own just as much (`.json`, `.pdf`, `.pdb`, `.nc`, `.tap`, `.g`) open in
  Fasetka when you choose it, but are not claimed for it.
- File-manager thumbnails (GNOME, KDE and other freedesktop file managers; Windows Explorer).
- Tooltips have padding and round corners. "About the file" lists every row in a list that scrolls; a long
  value shows in full, wrapped, in its tooltip.
- Downloads: Windows installer (.exe) and portable .zip; Linux AppImage, .deb, .rpm and .tar.gz;
  macOS .dmg and .zip. On Linux, our own signed apt, dnf and zypper repositories keep Fasetka updated
  with the system: https://fasetka.com/install.html
