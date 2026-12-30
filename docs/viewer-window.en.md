# 3D Viewer — how to use it

> Українською: [`viewer-window.md`](viewer-window.md).

## In the applications menu (Linux)

When Fasetka runs straight from an unpacked `.tar.gz`, GNOME does not know its name and icon and shows
"app.fasetka" in the top bar. One command adds Fasetka to the applications menu (in `~/.local/share`, no password), with
its name, icon and the path to this very file:

```bash
./fasetka --install-desktop
```

Remove it with `--uninstall-desktop`. The `.deb` and `.rpm` packages and the Fasetka repository do this on their own.

## Opening a model

- **Drag a file** onto the window — the card turns blue — and drop it.
- **Open** in the header, **Choose file** in the middle, or **Ctrl + O** (Cmd + O on macOS).
- From the list of files opened before, in the **Files** card on the left (newest first; the open one is highlighted). The top button of the left bar opens the card. The search box above filters it by name. A grey entry means the file
  is gone from the disk; clicking it removes it from the list.
- From the command line: `fasetka model.stl` (this is also how "Open with" in a file manager works).

**STL** (binary and ASCII), **OBJ** (with its `.mtl` and textures next to it), **glTF** (both `.glb` and
`.gltf` with its `.bin` and pictures next to it), **3MF**, **PLY** and Unity packages (below) are built in; **FBX**, **STEP**, **IGES**, **VRML**,
SolidWorks, DXF and DWG drawings and dozens more come with modules (below). Every format is listed in About; a grey
label there means its module is off. The program tells the format **by the file's content**, not its extension: an OBJ
renamed to `.stl` is reported as "this is OBJ, not STL". Large files load in the background with a percentage in the status bar, and the
window stays responsive. If a file fails to open, the status bar says why in red, and the previous model stays on screen. A `.fasetka` scene made with Fasetka Pro opens for viewing too.

## Several files and folders

- The **Open** dialog takes several files (Ctrl or Shift + click).
- **Open folder** — the folder button next to Open, the **Choose folder** link in the middle, or
  **Ctrl + Shift + O**. It takes the 3D files the program can read from the folder and its subfolders (the folder's own first),
  sorted by name: `part2` before `part10`.
- Drop several files or a folder on the window — the same.
- From the command line: `fasetka a.stl b.obj` or `fasetka ~/Models`.

A group shows in the **Files** card below the files opened one by one — the **folder's name** (hover it for the path) or
**Selected files**, and "2 / 12". Files of the folder are not added to the single files. One model
is on screen; **PgDn / →** goes to the next, **PgUp / ←** to the previous (round the end), as do the ‹ › arrows next to
the file name in the header or a click in the list. A file that fails to open is greyed with the reason in its
tooltip; it does not stop you going on. Search filters the folder too. The folder stays listed when you open a single file; remove it with the × on its header. Open another folder and it gets a group of its own, newest on top (while the program runs); clicking a header folds the group. The arrows step through the group the current file came from.

## Units

There are two separate questions: **what the file's numbers mean** and **what to show sizes in**.

- **File units** in the **Model** card (the cube button on the right): what the numbers mean. glTF, 3MF, STEP, USD, COLLADA and others say it themselves; then
  the row just says, for example, "m · from the file". STL, OBJ and PLY store no units: "20" may be 20 mm or
  20 m, so here is a **mm / cm / m / in** switch. The program guesses: STL is **mm** (what CAD tools and
  slicers write), but a part under 1 "mm" is metres; OBJ, PLY and the like are **mm**, but a model under 10
  units is metres. First the program looks at who wrote the file: an OBJ or PLY from **Blender** is always
  metres, whatever the size (Blender works in metres), and a comment such as "uses centimeters as units" (Maya)
  names the unit outright. A choice you made for a file is **remembered** and wins over the guess: if "cm" was
  picked once, the file opens in cm until you click another.
- **Show in: auto / mm / cm / m / in**: what dimensions, volume (cm³ for millimetres), grid labels and the
  grid cell in the status bar are shown in. It **converts**, it does not relabel: a 0.27 m drone is
  "270 mm" or "0.27 m", as you choose. Auto is millimetres up to 2 m, metres above, inches for inch files.
  This choice is the same for every file and is remembered.

## Up axis

Below the units in the **Model** card is an **Up: Z / Y** switch. The program shows models Z-up, like CAD tools and slicers;
Blender, glTF and most OBJ files are Y-up, and such a model would lie on its side. If it does, press **Y**:
it turns a quarter turn and stands up. STL defaults to **Z**. The choice is remembered per file too.

Volume is computed only for a **closed** mesh. If the model has holes it shows "—": a wrong number would
look exactly as confident as a right one.

## Moving the view

| Action | Mouse / keys |
|---|---|
| Rotate | left drag |
| Pan | right or middle drag |
| Zoom | wheel — toward the point under the cursor; or the **+ / −** buttons at the top right |
| Fit the model | **Fit to view** button, **A**, **Home**, **Shift+F**, **Num .**, or double-click |
| Turn around the model's centre (zoom stays) | **F** |
| Snap to the nearest straight view (grid level) | **Align view** button or **L** |
| Back to the default angle | **Reset view** button or **R** |
| Solid / Wireframe / X-ray | **1 / 2 / 3** |
| Help | the "?" button in the header or **F1** |
| Look straight at a side, edge or corner | click a face, an edge bevel or a corner of the **view cube** at the bottom left |
| Look from an axis | click X, Y or Z next to the cube |
| Full screen | header button or **F11**; leave with **F11** or **Esc** |
| Light / dark theme | the moon / sun button in the header; right-click for "Match system / Light / Dark". By default the theme follows the system |
| Glass style | right-click the moon / sun → "Glass": see-through panels over a soft colour background, light or dark |

**Z is up**, as in CAD and 3D printing. The model stands on the "bed": centred in X and Y, bottom at Z = 0.

### View cube

At the bottom left of the viewport stands a **cube**, with the X, Y, Z axes coming out of its lower corner. It turns
with the camera, so you always see which side you are looking from. Its faces read **Top / Bottom / Front / Back /
Left / Right** (front is the −Y side, right is +X).

- **26 views**: 6 faces, 12 edges (the bevelled strips between faces) and 8 corners (the small triangles). Click
  any of them and the camera turns smoothly, in about a third of a second, to face it. Only the angle changes: the
  zoom and the point the camera turns around stay. To get the whole model in the frame, press **A** or **Home**. The
  tooltip names the view, such as "Front, right, top".
- **Top and bottom** look exactly at 90°, not 89° as when rotating with the mouse, and the grid comes out straight:
  the turn around Z goes to the nearest quarter turn.
- **L** (Align view) puts the camera in the nearest of these 26 views — for when the mouse got it almost straight.
- The turn takes **the short way round**. Any click or wheel in the viewport stops it where it is.
- An orthographic or perspective camera stays as it was.
- **Turn off** the cube together with the axes with the **Coordinate axes** switch in the **Display** card.

## Display

- The **Display** card opens with the eye button on the right.

- **Mode** at the top of the viewport: **Solid**, **Wireframe** (visible edges only) or **X-ray** (see-through).
- **Grid**: planes perpendicular to X, Y and Z, each on its own. Default: the floor (⟂Z) and one wall (⟂X). Labels are in the Show in units.
- **Coordinate axes**, **Shadows** (on the floor), **Orthographic camera** — switches.
- **Material** — five colours and **Own colour…** with a colour picker and a hex code. When the file has colours of its
  own (materials, textures, vertex colours), a **Colours from the file** swatch comes first and the model opens with them.
  Any other swatch paints the whole model in one colour; **Colours from the file** brings the file's colours back.

Materials written in the file look like themselves: metal mirrors its surroundings, glass shows what is behind it, and
lacquer, frosted glass and brushed metal are drawn too. They are read from glTF / GLB, FBX, USD, OBJ, `.blend` and three.js
JSON.

## OBJ

An OBJ usually comes with a `.mtl` material file and texture pictures. The program looks for them in the
OBJ's folder — even when the `.mtl` holds a path from another computer (`C:\Users\…\tex.png`) or the name
in a different case. Without the `.mtl` or a texture the model still opens, grey or untextured, and the
status bar says what is missing. Lines, points, curves and surfaces in an OBJ are not shown; the status bar
says so too.

OBJ stores no units (**mm** by default) and is most often written Y-up, so OBJ defaults to **Y**.

## glTF / GLB

glTF is **metres** and **Y-up** by its standard, so the model stands and has the right size right away. The node
tree is gathered into one model; each part keeps its colour, textures and material (metalness, roughness, normal maps,
glass, lacquer). Cameras and lights from the file are not shown; for animation see "Animation". Files
compressed with **Draco** are opened by the `fasetka-draco` module (without it the status bar says to turn it
on); **meshopt** compression (gltfpack) opens anyway. KTX2
and WebP textures without a PNG/JPEG fallback are skipped with a warning.

## 3MF

A 3MF says which unit it is in (mm by default) and is Z-up, like slicers. Every part of the build opens in
its place, including parts from other model files in the package; slicer supports are left out. 3MF colours
(base materials, colour groups) show through **Colours from the file**. 3MF textures and the filament colours
PrusaSlicer / Bambu Studio keep in their own settings are not read; lattices (Beam Lattice) are drawn as
tubes with rounded ends; an implicit (Volumetric / Implicit, as Gladius writes it) shape is built from its formula within its box.

## PLY and point clouds

PLY — ASCII or binary — opens with vertex normals and colours. It stores no units (**mm** by default) and
defaults to **Z-up**. A PLY without faces is a **point cloud** (what scanners save): each point is drawn as a
small square, the Model panel shows the number of points instead of triangles, there is no volume, and
Wireframe and X-ray do not apply — there are no faces to draw.

## Modules

Some formats are opened by **modules** — separate `fasetka-….so` files (`.dll` on Windows, `.dylib` on macOS)
in the `modules` folder next to the program. A module that is off is not loaded at all, so the program stays
light. The **Modules** window opens from About or by clicking a grey format label there: it shows
which modules are there and what they open, and turns them on and off. "Runs": **In the program** is the
fastest; **Separately** runs the module as its own process, so if it crashes on a broken file the window stays
open; **Auto** does what the module suggests (the CAD module, Draco, USD and Rhino run separately).

| Module | Formats |
|---|---|
| `fasetka-fbx` | FBX |
| `fasetka-cad` | STEP and STPZ, IGES, BREP, XAO, Parasolid (`.x_t`, `.x_b`), the exact geometry of SolidWorks (`.sldprt`, `.sldasm`) (on OpenCASCADE) |
| `fasetka-exchange` | VRML (`.wrl`, `.wrz`), X3D (`.x3d`, `.x3dv`, `.x3dz`), IDF (`.emn`), COLLADA (`.dae`), KMZ, 3DS, AMF, DXF (2D drawings and 3D), PCD, XYZ, VTK, MagicaVoxel (`.vox`), three.js JSON, U3D, 3D PDF (with U3D), Quake II MD2, BVH, VDA-FS (`.vda`), 3D XML (`.3dxml`), LightWave (`.lwo`), LDraw (`.ldr`, `.mpd`, `.dat` parts), PDB (`.pdb`, `.ent`), G-code (`.gcode`, `.nc`, `.ngc`, `.tap`…); Gaussian Splatting SPZ (`.spz`); SolidWorks parts and assemblies in 3D; the pictures inside native Inventor, Solid Edge, Fusion, SketchUp and CATIA V5 files |
| `fasetka-dwg` | AutoCAD DWG (`.dwg`, R14 to 2018) — drawn like DXF; always runs separately |
| `fasetka-draco` | Draco (`.drc`, a mesh or a point cloud) and glTF compressed with Draco |
| `fasetka-usd` | USD (`.usd`, `.usda`, `.usdc`, `.usdz`) |
| `fasetka-rhino` | Rhino (`.3dm`, versions 1–8) |
| `fasetka-ifc` | IFC (`.ifc`: IFC2x3, IFC4, IFC4x3) — buildings (through web-ifc) |
| `fasetka-jt` | JT (`.jt`, versions 8–10) — Siemens NX, Teamcenter, Solid Edge, CATIA |
| `fasetka-blend` | Blender (`.blend`, versions 2.48–5.0, compressed too) |

## Animation

When a glTF / GLB, FBX or COLLADA (`.dae`) file has animation, it plays at once and a bar appears at the bottom of the view:
**play / pause** (or **Space**), the animation's name (click: a list, when the file has several), a time track
to drag, and the time. Everything the file moves moves: nodes, the skeleton (skinning) and morph targets. Frames
are computed once when the file opens (30 per second), so playing costs the processor nothing. A very long
animation of a big model is taken more sparsely, and what does not fit in 512 MB is only named. The Model panel
says "Animation: 3.2 s · 96 frames · 30 fps · 19 bones". Sizes and the grid follow the first frame.

These move too: an **OBJ with a vertex cache** next to it (`.mdd` or `.pc2` of the same name — from Blender, 3ds Max,
LightWave; the cache itself can be opened too, then the OBJ next to it is taken), **Quake II** models (`.md2`, the
animations by the frames' names, the skin from a picture next to it; the Model card switches between several skins) and **BVH** (motion capture: the skeleton as bones).

## About the file

At the bottom of the Model panel, **About the file** shows what the file says about itself — the program that
wrote it, the STEP schema (AP203 / AP214 / AP242), author, organization, date, how many materials and textures,
animation (length, frames, bones; in formats where it is not played, only that it is there). What does not fit folds into "N more…" with
everything in its tooltip. Clicking a row copies its value, and the tooltip says "Copied" for a moment. A **web
address** (such as a Thingiverse page in a 3MF comment) is blue: a click opens it in the browser. Right-click any row
for **Copy**, and for an address also "Open the link".

## Who writes what, and how to open it

| Program | Save as | What you see |
|---|---|---|
| KiCad | VRML (`.wrl`, 3D viewer → Export), STEP, IDF (`.emn` + `.emp`) | the board with parts and colours; IDF without colours, 2.5D |
| Altium Designer | STEP, VRML, IDF | the same |
| SolidWorks, Inventor, Fusion, FreeCAD | STEP (`.step`, `.stp`), IGES, STL | assemblies with names and colours (STEP) |
| SolidWorks, Solid Edge, NX, Onshape | Parasolid (`.x_t`, `.x_b`) | bodies and assemblies with face colours |
| SolidWorks, CATIA (car industry) | VDA-FS (`.vda`) | surfaces and trimmed faces, no colours |
| NX, Teamcenter, Solid Edge, CATIA | JT (`.jt`) | assemblies with colours, the finest level of detail |
| Revit, ArchiCAD, Tekla, Allplan | IFC (`.ifc`) | the building with colours; counts of walls, windows, doors in About the file |
| CATIA, SolidWorks, 3DEXPERIENCE | 3D XML (`.3dxml`, with tessellated geometry) | assemblies with colours |
| SolidWorks | `.sldprt`, `.sldasm` as they are | the model in 3D with exact surfaces (an assembly together with the files of its parts), else from its display mesh, or the preview picture |
| AutoCAD, BricsCAD, DraftSight | DWG (R14–2018), DXF | 2D drawings with hatches, blocks, dimensions and text; 3D faces and meshes from DXF |
| Rhino | `.3dm` as it is (not "save small") | meshes, SubD, blocks, layer colours |
| Blender | `.blend` as it is, or glTF / GLB, FBX, OBJ, USD | `.blend`: meshes without modifiers; exports: with them |
| SketchUp, Google Earth | COLLADA (`.dae`), KMZ | models with textures |
| Apple (AR), Pixar | USDZ, USD | the scene with textures |
| 3D printing, slicers | STL, 3MF, AMF; G-code from the slicer | 3MF and AMF with colours and units; G-code as the printed path |
| Unity Asset Store | `.unitypackage` as it is | the 3D models inside, one after another |
| LeoCAD, Stud.io, LDCad | LDraw (`.ldr`, `.mpd`) | brick models with LDraw colours |
| RCSB Protein Data Bank | PDB (`.pdb`) | atoms and bonds |
| Scanners, lidars | PLY, PCD, XYZ / PTS | point clouds with colours |
| Scaniverse, Polycam, Luma, Postshot | PLY (3DGS), `.splat`, `.spz` | Gaussian Splatting scenes: splats, not triangles |
| ParaView, simulations | VTK (`.vtk`, `.vtp`, `.vtu`) | surfaces and mesh shells |
| MagicaVoxel | `.vox` | cubes from the palette |
| three.js | JSON (`toJSON()`), glTF | objects and colours |
| 3D Studio (old) | `.3ds` | objects with materials |
| KiCad 10, Altium, Acrobat | U3D (`.u3d`), 3D PDF with a U3D model | objects with materials, textures and vertex colours |

**What does not open, and why.** No format shows cameras or lights: this is a model viewer; animation plays for the formats listed under “Animation”.
Parasolid version 6 and older (before 1995) does not open. A 3D PDF with a PRC model (what most
CAD programs write) does not open: there is no open PRC reader — save as STEP from the CAD program. Inventor
(`.ipt`), CATIA, NX and Creo files are closed formats without free libraries: save as STEP (see below for what is
shown of them anyway). SolidWorks files open in 3D (see below).
Altium `.PcbDoc` and KiCad projects (`.kicad_pcb`) are not 3D: export VRML, STEP or IDF.

## Parasolid (.x_t, .x_b)

Parasolid is the kernel of SolidWorks, Solid Edge, NX, Onshape and others; `.x_t` is its text exchange file,
`.x_b` the binary one. Bodies, assemblies with their parts placed, and face and body colours open; sizes are in
metres, as Parasolid writes them. Files from version 7 (1996) to today's are read by the published format: newer
files carry a description of their own schema. Surfaces: planes, cylinders, cones, spheres, tori, B-splines,
offset, swept and spun surfaces; rolling-ball fillets are built as a tube around the fillet's spine. What cannot
be built ("foreign" PE geometry) is skipped, and the program says how many faces.

## SolidWorks parts and assemblies

A SolidWorks part (`.sldprt`) keeps its exact bodies (Parasolid). The `fasetka-cad` module reads them straight from
the file: the model opens with its exact surfaces and edges, and Drawing (Pro) dimensions it as it does a STEP file.
The configuration shown is the one the part was last saved in.

An assembly (`.sldasm`) has no exact bodies, only the files of its parts do. Keep those files in the assembly's
folder: Fasetka finds them by name. In assemblies of SolidWorks 2023 and later, a part whose file is not there is shown
from the display mesh; older assemblies need all of their parts.

When the exact bodies cannot be read in full, or the module is off, you see the display mesh: the triangles SolidWorks
itself draws the model with. It can be turned and measured, but these are not the exact surfaces, and a warning
says so; for those, save as STEP or Parasolid. A file without the mesh shows its preview picture, as below; drawings
(`.slddrw`) always do.

## Native files of CAD programs — the picture only

Native SolidWorks drawings (`.slddrw`) and files without a display mesh, Inventor (`.ipt`, `.iam`, `.idw`, `.ipn`), Solid Edge (`.par`,
`.psm`, `.pwd`, `.dft`), Fusion (`.f3d`, `.f3z`), SketchUp (`.skp`) and CATIA V5 (`.CATPart`, `.CATProduct`,
`.CATDrawing`) files are closed: only the program itself opens the model. Most of them keep a picture of the model
for the file browser, though, and that picture is shown — on a card, from the front, with a status line saying it
is a picture and that the model should be saved as STEP or Parasolid. The same picture becomes the file's
thumbnail. Rotating it makes no sense: it is the snapshot the program saved. Solid Edge files usually have no
picture; then the program says it is a native file to save as STEP.

## Blender (.blend)

A `.blend` of any version from 2.48 to 5.0 opens, compressed (gzip or Zstandard) too. The active scene is shown:
the mesh objects visible in renders, in place (parents, collection instances), UVs, colour attributes,
materials (the Principled BSDF node's Base Color, in old files the material colour) with a texture when it is
packed into the file or lies next to it, and the scene's units. **What there is not without Blender itself:**
modifiers (Subdivision, Mirror, Array, Boolean…) and Geometry Nodes are not applied — the file holds only the
original mesh, so the model may look different from Blender, and the program says so, naming the modifiers.
Curves, text and metaballs are not meshes and are skipped. To see the model exactly as in Blender, export GLB.

## U3D and 3D PDF

U3D (ECMA-363) is how KiCad 10, Altium and Acrobat put a 3D model in a PDF. The scene's nodes with their
matrices open, meshes at full resolution (both plain and "progressive" ones, which add to the model in steps),
materials, the first texture and vertex colours. Lines, points, lights and animation are not shown. A 3D PDF
opens when its model is U3D: the program finds it in the PDF itself, with no full PDF parsing. When there are
several models, the first is shown and the others are mentioned. A PDF with a PRC model, a PDF without 3D and an
encrypted PDF are "not supported", with the reason.

## VRML and X3D

VRML 2.0 (`.wrl`, gzipped `.wrz`) and its successor X3D — the format of component 3D models in KiCad and
Altium, and of old 3D worlds. Transforms, reused nodes (`USE`), nested files (`Inline`), colours and textures,
primitives (box, sphere, cylinder, cone), elevation grids, extrusions, lines and points open. Animation and scripts are not
shown. VRML is metres and Y-up; KiCad models ("kicad" or "StepUp" in the file's header) are
tenths of an inch and Z-up, like the board. VRML 1.0 does not open.

## Rhino 3DM

Rhino saves the meshes it shows NURBS with, and those are what you see: meshes, solids, extrusions, SubD,
blocks in their places, colours as Rhino shows them (the object's, layer's, material's or block's); hidden
objects and layers stay hidden. A file saved small (without meshes) shows its plain surfaces only and says
so about the rest; a file of curves alone says it has only curves. Units from the file; Z up.

## USD and USDZ

USD (Pixar; text `.usda`, binary `.usdc`, either as `.usd`) and USDZ (the AR archive of iPhone and iPad). The
scene opens with its transforms, the files it pulls in (`references`, `payload`, `subLayers` next to it),
default variants, UsdPreviewSurface colours and textures, `displayColor`; a skinned model in its bind pose.
Animation, cameras and lights are not shown. Units come from `metersPerUnit` (centimetres when not given, as
USD says), up from `upAxis`.

## COLLADA and KMZ

COLLADA (`.dae`) is the XML exchange format of 3D programs (SketchUp, Blender, 3ds Max, robots in ROS). The
scene opens with all its nodes and repeats, polygons of any shape, material colours and textures, and a
skinned model in the pose it was modelled in; its animation plays. Cameras, lights and lines are not shown; holes in
polygons (rare) are left filled, with a warning. Units and up come from the file.
KMZ (Google Earth, 3D Warehouse) is an archive with a `doc.kml` description and COLLADA models inside: the
models open with their scale and rotation, several of them in their places on the ground relative to each
other; in metres.

## 3DS, AMF, DXF and DWG

- **3DS** (3D Studio): objects with their faces, materials with colour, transparency and a texture (the
  picture file next to it), UVs. 3DS has no units; Z-up.
- **AMF**, the 3D-printing successor of STL: objects, colours (of vertices, triangles, volumes, materials),
  several copies on the build plate (`constellation`), units from the file; plain or zipped.
- **DXF** (AutoCAD R12 to 2018+, text and binary): 2D drawings — lines, polylines with arcs, circles, arcs,
  ellipses, splines, solid hatches (filled) and patterned ones (by their outline), dimensions with their
  numbers, text (`TEXT`, `MTEXT`, attributes; Cyrillic from old Windows-1251 files too) — and 3D faces
  (`3DFACE`), polygon meshes (`POLYLINE`), `MESH`, blocks with their inserts (`INSERT`, arrays too). Colours by
  AutoCAD index or by layer; colour 7 is dark on the light theme and light on the dark one. Each layer is a
  part. A flat drawing opens seen from above. ACIS solids (`3DSOLID`) are not read — a warning says so. Units
  from `$INSUNITS`.
- **DWG** (AutoCAD R14 of 1997 to 2018, which every AutoCAD since still saves): the same as DXF, through the
  `fasetka-dwg` module, always in the separate sandboxed process. Older files (R13 and before) and files saved
  with a password get a message saying so; save them as DXF or a newer DWG.

## Unity packages (.unitypackage)

A Unity package opens like a folder: every 3D model inside it (FBX, OBJ, glTF, BLEND… whatever this build reads)
is listed in the **Files** card, and PgUp / PgDn step through them. Pictures the model names are taken from the same
package. Scripts, prefabs, scenes and Unity materials are not assembled, so a model may come without its
textures; a package with no models says so.

## Point clouds and scientific meshes: PCD, XYZ, VTK

- **PCD** (Point Cloud Library): a point cloud with colours and normals; text, binary and compressed. Points
  without coordinates (the holes of a scanner's organised cloud) are left out, with a warning.
- **XYZ / PTS**: text, a point a line: `x y z`, then a colour (0–255 or 0–1) or a normal; PTS has an
  intensity too. Spaces, commas or semicolons between.
- **VTK** (ParaView, simulations): the legacy `.vtk` (text and binary) and XML `.vtp` / `.vtu` (compressed
  too). Surfaces as they are; volume cells (tetrahedra, hexahedra, wedges, pyramids) by their outer shell.
  Point colours and normals when given. No units; Y up, as ParaView shows it.

## Gaussian Splatting: PLY (3DGS), `.splat`, `.spz`

A scene rebuilt from photos or video (Scaniverse, Polycam, Luma, Postshot, Jawset, gsplat) is not
triangles but millions of see-through coloured blobs, Gaussians. Fasetka draws them as such: each one a
soft ellipsoid of its colour and opacity, back to front, so the scene looks like the photos.

- **PLY (3DGS)**: the INRIA paper's format, a PLY with `f_dc_*`, `opacity`, `scale_*`, `rot_*` fields.
  Recognised by itself, no switch needed (before, it opened as a grey point cloud).
- **`.splat`** (antimatter15): 32 bytes a splat, no header.
- **`.spz`** (Niantic, versions 1–4): Scaniverse's compressed format; the `fasetka-exchange` module.

Good to know:

- **Colour**: the base one, the same from every angle. A file may hold spherical harmonics of degree 1–3
  (the Model panel says which), but the degree-0 colour is what is shown.
- **The camera** frames the dense part of the scene: in a scan the object sits inside a far-off shell of
  sky and background, and the full bounds would show only that shell. The panel's dimensions are of the
  dense part too.
- **Units**: metres (reconstructions are about life size, but the file does not say). Y is up.
- **Modes** (shaded, wireframe, x-ray) do not apply to splats, and there is no volume. The floor grid lies
  under the splats.
- Splats are sorted back to front in the background, so turning the view never stalls; until the new
  order is ready, the frame is drawn in the previous one.

## MagicaVoxel and three.js JSON

- **MagicaVoxel** (`.vox`): voxel models — each voxel a cube of its colour from the file's palette (or
  MagicaVoxel's default one), faces between neighbours left out; several models stand where the file's scene
  puts them. One voxel is one unit; Z up.
- **three.js JSON** (`.json`, from `toJSON()` or the three.js editor): the object tree with its matrices,
  `BufferGeometry` (positions, normals, UVs, colours, indices, material groups), material colours and textures (embedded in the file or a picture next to it); metres, Y
  up. The old format 3 (Geometry with faces) does not open.

## LightWave, LDraw, PDB and G-code

- **LightWave** (`.lwo`: LWO2, LWO3 and the old LWOB) — every layer, a part per surface with its colour
  and UV-mapped picture (the picture file next to the model). LWO3 surfaces by name only, in grey.
- **LDraw** (`.ldr`, `.mpd`, `.dat` parts) — brick models: colours from `LDConfig.ldr`, the parts' edges
  as lines. Parts come from the file itself (an `.mpd` holds several), the model's folder and the **LDraw
  parts library** (`complete.zip` from ldraw.org, unpacked). The program looks for it by itself (`~/ldraw`,
  `/usr/share/ldraw`, `C:\LDraw`, the `LDRAWDIR` variable, a folder above the model); another folder can be
  chosen in the **Modules** window → “LDraw parts library” → “Choose folder…”. Without the library only what
  the file holds is shown, with a warning. 1 LDU = 0.4 mm.
- **PDB** (`.pdb`, `.ent`) — the first model's atoms as balls in CPK colours, bonds as lines. PDB numbers are
  ångströms; the program shows them as millimetres (1 Å = 1 mm), and the format says so: “PDB · Å”.
- **G-code** (`.gcode`, `.gco`, `.nc`, `.ngc`, `.tap`, `.g`) — the tool path as lines. A 3D printer's file
  (one that extrudes, `E`) shows what is printed, blue at the bottom to red at the top, without travel moves;
  a mill's or a laser's shows cuts in orange and rapid moves (`G0`) in grey. Arcs `G2`/`G3`, inches `G20`,
  relative `G91` and `G92` are followed. If the slicer wrote the print time and the weight of plastic
  into the file, the Model card shows them.

## IDF (circuit boards)

IDF is how board design programs (Altium, KiCad, P-CAD) talk to mechanical CAD. It is two files: the board
`.emn` (outline, cut-outs, holes, where each component sits) and the library `.emp` next to it, with the same
name (outline and height of each package). Open the `.emn`: the board becomes a green plate with its holes,
components grey blocks of their height on the top or bottom, each a part named by its reference (U1, R5…).
Without the `.emp` only the board shows, with a warning. IDF has no colours and no real component shapes —
VRML or STEP have them. Units come from the file (millimetres or thousandths of an inch), Z-up.

## FBX

FBX (Autodesk; binary and ASCII) is read by the open ufbx library, no Autodesk software needed. The model is
turned into metres and Z-up and stands right away; colours and textures come embedded or from files next to
it. NURBS curves are drawn as lines and NURBS surfaces as surfaces. Animation plays, see “Animation”. Cameras and lights are not shown.

## STEP

STEP is a CAD format: it holds exact surfaces, not triangles, and they have to be split into triangles.
The **`fasetka-cad`** module (built on OpenCASCADE) does that. Without it, or with it off, the STEP label is
grey and a STEP file says which module it needs. Assemblies open with every part in its
place and with part and face colours (through **Colours from the file**); the unit comes from the file. The same module opens **IGES** (with colours), **BREP** and **XAO** (as
KiCad exports them; they carry no unit — mm by default) and gzipped STEP, **`.stpz`**. Opening another
file stops a large one. If the module fails on a file, the program says so and carries on.

All of this except the units is remembered between runs.

## Screenshot

The camera button on the right opens the **Screenshot** window with a picture of the 3D view, without labels and buttons.
Pick the size, **1×**, **2×** or **4×**, and press **Copy** or **Save PNG**. The file goes next to the model by default and
is named after it.

- **SVG** is the same picture inside an SVG file. It goes into Inkscape, Illustrator, Figma, a website or a document like
  any SVG. It is not made of vector lines, so take 2× or 4× for print.
- **No background** (Pro) makes the background transparent.
- **Lines** (Pro) is a true vector: the model's outline, sharp edges and open borders as seen now, without hidden lines.
  It scales without loss, for print, instructions, laser cutting or a logo.

## What is stored where

The user settings folder (on Linux `~/.local/share/Fasetka/Fasetka/`):

- `recent.txt` — recent files and the unit and up axis chosen for each;
- `settings.txt` — view settings, window size and position.

Both are plain text; delete them to start from the defaults.

## About

The "i" button in the header: version and build date, graphics backend, platform, and **Library licences** —
the full licence texts of SDL, Dear ImGui and the Inter font that ship with the program. **Licence agreement** has the terms of use,
**Modules** the format modules, **Pro key** the key of Fasetka Pro.

## Diagnostics

**F12** opens a panel with the graphics backend (Vulkan / Direct3D 12 / Metal), GPU and driver.

If Fasetka closed unexpectedly, the next start says so and offers **Send report**. Nothing is sent without your click. The
report holds the version, the system, the graphics card and where the program stopped, without file names or paths.
