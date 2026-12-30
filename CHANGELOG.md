# Changelog

Every release has a section here; the release workflow
(`.github/workflows/release.yml`) refuses a tag whose version has no section, and the section becomes
the text of the GitHub release. Format: [Keep a Changelog](https://keepachangelog.com/), versions:
[SemVer](https://semver.org/) — new formats MINOR, fixes PATCH.

## [Unreleased]

## [1.1.0] — 2026-12-27

Fasetka Pro arrives, and the window gets a new layout. Everything that was free stays free.

### Changed

- New layout: the 3D view fills the whole window. Tools sit on floating icon bars at its left and right edges, and their
  cards no longer cover each other. Screenshots open in a window of their own.
- The view cube only turns the camera; the zoom and the point it turns around stay. **L** (Align view) snaps the view to
  the nearest straight one, **F** turns the view around the model's centre, **A** or **Home** (also Shift+F, Numpad . and
  double-click) fits the model to the view, **R** resets.
- Licence agreement for Fasetka and Fasetka Pro in all 18 languages: About → Licence agreement, and fasetka.com/terms.
- The Windows installer speaks all 18 languages of the program and shows the licence agreement in each of them.

### Added — free for everyone

- SolidWorks parts (.sldprt) open with their exact surfaces and edges, read straight from the file. Assemblies (.sldasm)
  do too when the files of their parts are in the same folder. What cannot be read exactly is shown from the display mesh.
- Gaussian Splatting: scenes rebuilt from photos and video open as real splats: PLY, `.splat` and `.spz`.
- Materials from the file: metal mirrors its surroundings, glass shows what is behind it, lacquer, frosted glass and
  brushed metal are drawn. Read from glTF / GLB, FBX, USD, OBJ, .blend and three.js JSON.
- 3MF: beam lattices (Beam Lattice) and shapes given by a formula (Volumetric / Implicit).
- FBX: curves and NURBS surfaces.
- glTF: AVIF textures and instanced copies (`EXT_mesh_gpu_instancing`). VRML / X3D: lines and points.
- Lightmap, ambient occlusion, bump, normal, specular and emission maps, a second UV set and texture transforms in glTF
  and three.js JSON.
- Quake II MD2: skins are found next to the model, and the Model panel switches between them. Any picture can be laid on a
  model with UVs and one material.
- G-code: the Model panel shows the print time and the weight of plastic that the slicer wrote.
- Scenes (`.fasetka`) open for viewing without Pro.
- Your own model colour: Display → Material, with a colour picker and a hex code.
- Screenshots: 1×, 2× or 4×, copy, PNG or SVG (the SVG holds the picture).
- Windows: File Explorer shows the model in its preview pane (Alt + P). Turning it there needs Pro.
- After a crash Fasetka says what happened and offers to send a report. Nothing is sent without your click, and the report
  has no file paths or names.
- The manual at fasetka.com/docs is in all 18 languages.

### Added — Fasetka Pro

Free to try for 7 days. The key is perpetual, works on up to 3 computers and includes a year of updates; every version
released in that year stays yours. The guide: fasetka.com/docs/pro.

- **Export** to STL, 3MF, OBJ, PLY, glTF (GLB), USDZ and STEP, one file or all open files at once. GLB and USDZ keep metal,
  roughness and glass.
- **Mesh to STEP**: flat areas of an STL become real faces, closed meshes become solids.
- **Measure**: distance, angle, radius, face to face and part to part. Measurements can be saved next to the model.
- **Section** along X, Y and Z with hatching, area and perimeter. The outline saves as SVG or DXF at 1:1.
- **Compare** two models: side by side, overlaid or as a map of deviations.
- **Visualisation**: materials, environments, light and camera; screenshots without background and as vector lines.
- **Scenes** of several files: move and turn parts, magnets that join them, an exploded view, undo. The exploded view also
  works on one file with several parts.
  - Mirrored copies of one or several parts at once, across a plane you choose. They are in the print cost and on the
    printer's bed straight away.
- **Drawings** from a 3D model with ISO and ESKD title blocks to PDF, SVG, DXF and DWG. Parts with exact geometry (STEP,
  IGES, Parasolid, SolidWorks) get their overall sizes, holes and slots dimensioned. A drawing is
  kept next to its model (`.fdrw`), and so are measurements (`.fmsr`).
- **Print cost**: weight, time and price for plastic and resin, for one part or a whole order.
  - An estimate from the shape, or the exact weight and time from a sliced file next to the model: G-code, or a sliced 3MF
    of Bambu Studio or OrcaSlicer. A mark says which of the two you see.
  - An order of several parts takes a sliced file for each part or one for the whole scene, and shows under every part how
    it was worked out, its weight and the cost of its material.
  - The parts lie on the bed of your printer, on as many plates as it takes. Long parts lie diagonally, and
    parts go into each other's hollows when that saves a plate. Turn them to any angle and move them by hand, then save
    the layout for a slicer: a file for each plate, or all plates in one file for Bambu Studio and OrcaSlicer.
  - A quote for the customer as PDF, Excel, Word, CSV or text, in all 18 languages.
  - Your own materials, printers and prices. A `printers.txt` in the settings folder adds printers on several computers.
- **Volume files** (DICOM, NRRD): slices and a 3D surface. Not a medical device, not for diagnosis.

### Fixed

- Windows: Fasetka starts on a computer without the Visual C++ Redistributable; the files it needs now come with it.
- Windows: files and folders with names in Cyrillic, Thai, Chinese or other letters outside English open again. The same
  when the Windows user's name is written in such letters.
- Fasetka starts on older Intel graphics (Haswell, Broadwell), and if one graphics driver cannot start, it tries another.
- Fasetka could crash while closing after a drawing or labels had been shown.
- Windows: a damaged file that stops the reader is no longer reported to Windows as a crash of Fasetka.
- SolidWorks assemblies of 2023 and later open in 3D.
- Parasolid files (.x_t, .x_b): cones, chamfers among them, opened the wrong way, so faces could be missing or bent.
- glTF files that take their data and textures from a neighbouring folder open.
- three.js JSON: a file with damaged numbers says so instead of opening with vertices in the wrong places.
- Texture maps got mixed up when several models were joined into one.
- An MDD or PC2 animation from Blender no longer folds the model it belongs to, and animations play smoothly between frames.
- Orthographic view: zooming far in no longer cuts away the front of the model
  ([#1](https://github.com/eneus/Fasetka/issues/1)).
- Letter shortcuts work with Ukrainian, Greek, Thai, Arabic and other keyboard layouts.
- Files panel: with a folder open, the list scrolls to the file on screen.
- Windows: thumbnails of glTF, OBJ, USD and other Y-up models stand upright, and glTF with Draco has a picture.
- Text of a 2D DXF or DWG was mirrored with the interface in Arabic.
- macOS: parts of some COLLADA models no longer disappear.

Third-party: libavif 1.3.0 and dav1d 1.5.1 (BSD-2-Clause).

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
