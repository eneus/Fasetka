# Changelog

Every release has a section here; the release workflow
(`.github/workflows/release.yml`) refuses a tag whose version has no section, and the section becomes
the text of the GitHub release. Format: [Keep a Changelog](https://keepachangelog.com/), versions:
[SemVer](https://semver.org/) — new formats MINOR, fixes PATCH.

## [Unreleased]

### Added

- Licence agreement for Fasetka and Fasetka Pro (English and Ukrainian): About → Licence agreement,
  a link under the buttons of the Pro card, the installer's licence page, EULA.txt in every archive and
  fasetka.com/terms. It says, among other things, that prices may change for future purchases and
  never for a key already bought.
- Crash reports: if Fasetka closes unexpectedly, a short report (and on Windows a small minidump) is
  saved in the settings folder under crashes/, and the next start says so and offers to open the
  folder. Nothing is sent anywhere.

### Fixed

- Fasetka no longer gives up on the graphics so easily: older Intel graphics (Haswell, Broadwell)
  can use Direct3D 12; if one graphics driver cannot start, the others are tried; and if a start
  died while setting up the graphics, the next start uses another driver. The "cannot start the
  graphics" message is translated and suggests updating the graphics driver.
- Windows: a file that makes the sandboxed reader stop is no longer reported to Windows as a crash
  of Fasetka (the viewer says what happened, as before).

## [1.1.0] — 2026-12-16

Fasetka Pro arrives, and the window gets a new layout. Everything that was free stays free.

### Changed

- New layout: the 3D view fills the whole window; tools sit on floating icon bars at its left and
  right edges, and their cards stack in one column, so panels never cover each other or the model.
  Screenshots open in their own window.

### Added — Fasetka Pro (paid key, one per person, up to 3 computers)

- Export to STL (binary and ASCII), 3MF, OBJ + MTL, PLY, glTF (GLB), USDZ and STEP, with units and
  up axis; "Export all" writes every open file (or every part of a scene) to a folder at once.
- Mesh to STEP: flat areas become real faces (a cube from an STL is 6 faces), closed meshes become
  solids, small holes are closed first and the status bar says so.
- Measurements: distance, angle, radius, face to face and part to part (with the smallest gap);
  measurements can be saved next to the model and come back when it is opened again.
- Sections along X, Y and Z with area and perimeter; the section outline saves as SVG or DXF at 1:1.
- Compare two models: deviation colours, best-fit alignment.
- Visualisation: materials, studio environments, camera, transparent-background screenshots.
- Scenes of several files: move and turn parts, explode view, save as `.fasetka`; magnets put a face of
  one part onto a face of another, or a peg into a hole.
- Drawings from 3D models (ISO and ESKD title blocks) to PDF, SVG, DXF and DWG.
- CT and MRI volumes (NRRD, DICOM): slices, surface by threshold. Not a medical device, not for diagnosis;
  patient data stays in the file panel and is left out of exports and screenshots.
- A 7-day trial on each computer.
- Pro is a perpetual licence with a year of updates: every version released within a year of the
  purchase works with Pro for good. Renewing the updates for another year is optional (fasetka.com/pro,
  "Renew updates" in the key window); the key window shows "Updates until …".

### Added — free for everyone

- Quake II MD2 skins are found in the `skins/` and `textures/` folders next to the model too, by the name
  in the file, the model's name or its folder's name; PCX pictures are read. When a model has several
  skins, the Model panel has a Skin row to switch between them.
- Any picture can be laid on a model with UVs and one material: "Choose a picture…" in the Skin row, or
  drag the picture onto the window. The choice is remembered for that model.
- Lightmaps, ambient occlusion, bump, normal, specular and emission maps, a second UV set and texture
  repeat / offset / rotation: three.js JSON (the lightmap example now looks as in three.js) and glTF
  (occlusion, normal and emissive textures, `KHR_texture_transform`, sampler wrap). About the file lists
  the maps.
- glTF: AVIF textures (`EXT_texture_avif`) in the program for the computer, and
  `EXT_mesh_gpu_instancing` (copies of a mesh are shown).
- VRML / X3D: lines (`IndexedLineSet`, `LineSet`) with their colours, and points (`PointSet`) when the
  file has nothing else.
- Third-party: libavif 1.3.0 and dav1d 1.5.1 (BSD-2-Clause).

### Fixed

- An MDD or PC2 vertex cache exported from Blender no longer folds the OBJ it animates: Blender writes
  the cache Z-up and the OBJ Y-up, so the cache is now turned to match the model (also LightWave's
  mirrored Z). A cache with another vertex count than the OBJ (e.g. a 24-point cube over an 8-vertex
  OBJ) is no longer applied, the viewer says it was written for another model.
- Animations play smoothly between their frames: vertices move in a straight line from one frame to
  the next instead of jumping (a 4-frame MDD at 1 frame a second used to step once a second).
- Orthographic view: zooming far in no longer cuts away the front of the model or lights it from
  inside ([#1](https://github.com/eneus/Fasetka/issues/1)).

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
