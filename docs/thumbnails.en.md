# 3D file thumbnails in the file manager

> Українською: [`thumbnails.md`](thumbnails.md).

Instead of a format icon, the file manager shows the model itself: from the same angle as "Reset view" in the
viewer, on a transparent background. A small program, `fasetka-thumbnailer`, draws it; it needs no graphics
card, and Fasetka does not open.

Thumbnails work **on Linux and Windows** for **STL, OBJ, glTF/GLB, 3MF, PLY**, and with the modules also for **FBX,
USD/USDZ, Rhino 3DM, Draco, VRML, X3D, COLLADA, AMF, VTK, MagicaVoxel, MD2, U3D, IDF, JT, IFC, 3D XML and VDA-FS**,
with the file's colours and textures. Blender files (`.blend`) show the picture Blender saved in them (when it did);
so do native SolidWorks, Inventor, Fusion, SketchUp and CATIA V5 files. On Windows they are left alone where the
CAD program installed thumbnails of its own. STEP, IGES and the
other CAD formats get none: reading them takes seconds. After updating the program, install the thumbnails again
(`fasetka --install-thumbnailer`) so the file manager learns about the new formats; the Windows installer does it by itself. macOS comes later.

## Turn it on (Linux)

```
fasetka --install-thumbnailer
```

The system asks for your password in its own window (Fasetka never sees it) and puts the thumbnailer, its entry
for file managers and the 3D file types into `/usr/local`. Then restart the file manager — `nautilus -q` for
Nautilus — and open a folder with models.

Turn it off: `fasetka --uninstall-thumbnailer`.

Works in Nautilus (GNOME Files) and in every file manager that reads standard `.thumbnailer` files: Dolphin,
Thunar, Nemo, Caja, PCManFM.

## Turn it on (Windows)

The installer turns the thumbnails on when its thumbnails box is ticked. With the `.zip` archive, or later, run:

```
fasetka.exe --install-thumbnailer
```

No administrator password: thumbnails are turned on for your user only. Explorer shows models in new windows; if a
folder still shows old icons, "Disk Cleanup → Thumbnails" clears them. If a format already had someone else's
thumbnails (3D Viewer, say), Fasetka remembers it and `fasetka.exe --uninstall-thumbnailer` puts it back.
`fasetka-thumbs.dll` must sit next to `fasetka.exe`.

Fasetka also shows the model in Explorer's preview pane (Alt + P). Sign out of Windows and in again once, so that
Explorer sees it. Turning the model there needs [Pro](https://fasetka.com/docs/pro-explorer).

## No thumbnails?

- **The file is in a hidden folder.** If any folder on the path starts with a dot (`~/.cache/…`, `.git/…`),
  GNOME makes no thumbnails there at all — by GNOME's own design.
- **The file is too large.** Files over **256 MB** are skipped, so opening Downloads never loads the machine.
  The thumbnailer also stops after **10 s** and **1 GB** of memory.
- **Thumbnails are off** in the file manager: in Nautilus, "Preferences → Show thumbnails". Nautilus makes no
  thumbnails for network drives by default.
- **glTF with a separate `.bin`** gets no thumbnail in Nautilus: GNOME shows the thumbnailer only the file
  itself, not its neighbours. GLB (all in one file) works; OBJ is drawn, but without its `.mtl` colours.
- **A large 3MF** over the limit shows the picture its slicer saved inside it, if there is one.
- **Old failures.** File managers remember files they could not thumbnail and do not try again. After
  updating Fasetka run `fasetka --refresh-thumbnails` to clear those records for 3D files.

## Safety

The thumbnailer starts on its own as soon as you open a folder, so it may meet a damaged or deliberately
broken file. Each file therefore gets its own process with time and memory limits, and the thumbnailer can
write only the thumbnail file. In GNOME it also runs in a sandbox without network or home folder. It never
uses the network.
