# Changelog / Що нового

Every release has a section here, in English and Ukrainian; the release workflow
(`.github/workflows/release.yml`) refuses a tag whose version has no section, and the section becomes
the text of the GitHub release. Format: [Keep a Changelog](https://keepachangelog.com/), versions:
[SemVer](https://semver.org/) — new formats MINOR, fixes PATCH.

## [Unreleased]

## [1.0.0] — 2026-12-10

The first release of Fasetka, a free, light viewer for 3D files.
/ Перший випуск Fasetka, безкоштовного легкого переглядача 3D-файлів.

### Added / Додано

- A 3D viewer for Linux, Windows and macOS (universal, macOS 12+): orbit, pan, zoom, view cube, grids,
  axes, solid / wireframe / x-ray, floor shadow, screenshots, light and dark themes, Glass style.
  It only views files and shows their parameters; it never changes them.
  / Переглядач 3D для Linux, Windows і macOS (universal, macOS 12+): обертання, зсув, масштаб, куб
  видів, сітки, осі, суцільний / каркас / рентген, тінь на підлозі, знімки екрана, світла й темна теми,
  стиль Glass. Програма лише показує файли та їхні параметри й ніколи їх не змінює.
- The window has no separate system title bar: the header is the title bar. Its empty parts move the
  window, a double click maximizes it, the edges resize it, and minimize / maximize / close sit at its right
  end (Windows 11 shows its snap layouts over maximize). On macOS the three system buttons sit in the header.
  `--system-titlebar` (or `window.systemTitleBar = true` in settings.txt) brings the system's back.
  / Окремого системного заголовка вікна немає: шапка програми і є заголовком. Її порожні місця перетягують
  вікно, подвійний клік розгортає, краї змінюють розмір, а кнопки «згорнути / розгорнути / закрити» —
  праворуч (на Windows 11 над «розгорнути» з'являються макети прикріплення). На macOS три системні кнопки
  стоять у шапці. `--system-titlebar` (або `window.systemTitleBar = true` у settings.txt) повертає системний
  заголовок.
- Interface in 18 languages: English, Ukrainian, German, French, Spanish, Italian, Portuguese,
  Portuguese (Brazil), Dutch, Polish, Finnish, Swedish, Norwegian, Japanese, Korean, Chinese
  (Simplified), Thai and Arabic. In Arabic the whole interface is mirrored, right to left.
  / Інтерфейс 18 мовами: англійська, українська, німецька, французька, іспанська, італійська,
  португальська, португальська (Бразилія), нідерландська, польська, фінська, шведська, норвезька,
  японська, корейська, китайська (спрощена), тайська й арабська. Арабською весь інтерфейс віддзеркалено,
  справа наліво.
- Safer file opening: every file is read in a separate sandboxed process with restricted rights and
  memory and time limits, so a damaged or malicious file is much less likely to harm the computer.
  While a file is being read (STEP can take seconds), the centre of the window shows a card with the file
  name and a progress bar.
  / Безпечніше відкриття: кожен файл читається в окремому процесі-пісочниці з обмеженими правами,
  пам'яттю й часом, тож пошкоджений чи шкідливий файл значно менше здатен зашкодити комп'ютеру.
  Поки файл читається (STEP — кілька секунд), у центрі вікна видно картку з назвою файлу і смужкою поступу.
- Built-in formats: STL, OBJ (+ MTL and textures), glTF / GLB, 3MF, PLY, MDD / PC2.
  / Вбудовані формати: STL, OBJ (+ MTL і текстури), glTF / GLB, 3MF, PLY, MDD / PC2.
- Format modules: FBX, STEP / IGES / BREP / Parasolid (OpenCASCADE, off by default), VRML / X3D, IDF,
  COLLADA, KMZ, 3DS, AMF, PCD, XYZ, VTK, MagicaVoxel, three.js JSON, Draco, USD / USDZ, Rhino 3DM, IFC, JT,
  3D XML, VDA-FS, Blender, U3D / 3D PDF, Quake II MD2, BVH.
  / Модулі форматів: FBX, STEP / IGES / BREP / Parasolid (OpenCASCADE, вимкнений типово), VRML / X3D, IDF,
  COLLADA, KMZ, 3DS, AMF, PCD, XYZ, VTK, MagicaVoxel, three.js JSON, Draco, USD / USDZ, Rhino 3DM, IFC, JT,
  3D XML, VDA-FS, Blender, U3D / 3D PDF, Quake II MD2, BVH.
- SolidWorks parts and assemblies (.sldprt, .sldasm) in 3D, from the display mesh SolidWorks saves in the
  file; when a file has none, its preview picture is shown instead. Inventor, Solid Edge, Fusion, SketchUp
  and CATIA V5 files show the preview picture saved inside them.
  / Деталі й збірки SolidWorks (.sldprt, .sldasm) у 3D, із сітки відображення, яку SolidWorks зберігає у
  файлі; якщо її немає, показується картинка попереднього перегляду. Файли Inventor, Solid Edge, Fusion,
  SketchUp і CATIA V5 показують картинку, збережену всередині.
- DXF drawings in 2D: lines, polylines with arcs, circles, arcs, ellipses, splines, solid hatches (filled)
  and patterned ones (by their outline), blocks, dimensions with their numbers, text (TEXT, MTEXT,
  attributes; Cyrillic from old Windows-1251 files too), from AutoCAD R12 to 2018+, text or binary. A flat
  drawing opens seen from above; colour 7 is dark on the light theme and light on the dark one. ACIS solids
  (3DSOLID) are not read.
  / Креслення DXF у 2D: лінії, полілінії з дугами, кола, дуги, еліпси, сплайни, суцільні штриховки (заливкою)
  і штриховки з візерунком (контуром), блоки, розміри з числами, текст (TEXT, MTEXT, атрибути; кирилиця і зі
  старих файлів Windows-1251), від AutoCAD R12 до 2018+, текстові й двійкові. Плоске креслення відкривається
  видом згори; колір 7 темний у світлій темі й світлий у темній. Тверді тіла ACIS (3DSOLID) не читаються.
- AutoCAD DWG drawings, R14 (1997) to 2018 — the format every AutoCAD since 2018 still saves: the same lines,
  hatches, blocks, dimensions and text as DXF, through the `fasetka-dwg` module (dwgio, MIT). It always
  reads in the separate sandboxed process. Older DWG files and ones saved with a password get a clear message.
  / Креслення AutoCAD DWG, від R14 (1997) до 2018 — формат, який зберігають усі AutoCAD від 2018-го: ті самі
  лінії, штриховки, блоки, розміри й текст, що й у DXF, через модуль `fasetka-dwg` (dwgio, MIT). Він завжди
  читає в окремому процесі-пісочниці. Старіші DWG і файли з паролем отримують зрозуміле повідомлення.
- Unity packages (.unitypackage) open like a folder: every 3D model inside (FBX, OBJ, glTF, BLEND… whatever
  this build reads) is listed in the left panel, PgUp / PgDn step through them, and pictures the model names
  are taken from the same package. When the model names no picture, as Asset Store models often do, its
  Unity material (.mat) gives the texture and colour, as in Unity. Scripts, prefabs and scenes are not
  assembled; a package with no models says so.
  / Пакети Unity (.unitypackage) відкриваються як тека: кожна 3D-модель усередині (FBX, OBJ, glTF, BLEND… усе,
  що читає ця збірка) — у списку в лівій панелі, PgUp / PgDn гортають їх, а картинки, які називає модель,
  беруться з того самого пакета. Якщо модель картинки не називає, як часто в моделях з Asset Store, текстуру й
  колір дає її матеріал Unity (.mat), як у самому Unity. Скрипти, префаби й сцени не збираються; про пакет без
  моделей так і сказано.
- LightWave (`.lwo`: LWO2, LWO3, LWOB) with surface colours and UV-mapped pictures; LDraw brick models
  (`.ldr`, `.mpd`, `.dat`) with LDConfig colours and part edges, the LDraw parts library found by itself or
  chosen in the Modules window; PDB molecules (`.pdb`, `.ent`) as balls and bonds in CPK colours; G-code
  tool paths (`.gcode`, `.nc`, `.ngc`, `.tap`…) as lines — a 3D print coloured by height, a mill's cuts and
  rapid moves.
  / LightWave (`.lwo`: LWO2, LWO3, LWOB) з кольорами поверхонь і картинками за UV; моделі з цеглинок LDraw
  (`.ldr`, `.mpd`, `.dat`) з кольорами LDConfig і ребрами деталей, бібліотеку деталей LDraw програма знаходить
  сама або її вибирають у вікні «Модулі»; молекули PDB (`.pdb`, `.ent`) кульками й зв'язками в кольорах CPK;
  траєкторії G-code (`.gcode`, `.nc`, `.ngc`, `.tap`…) лініями — 3D-друк кольором за висотою, різи й холості
  ходи фрезера.
- "Open with" for every format Fasetka reads: the Windows installer and the Store package, the macOS app and
  the Linux packages register them (Linux also knows DXF, DWG, LightWave, LDraw, G-code and Unity packages
  by name). Files other programs own just as much (`.json`, `.pdf`, `.pdb`, `.nc`, `.tap`, `.g`) open in
  Fasetka when you choose it, but are not claimed for it.
  / «Відкрити за допомогою» для кожного формату, який читає Fasetka: їх реєструють інсталятор Windows і пакет
  Store, програма для macOS і пакети Linux (Linux тепер знає й DXF, DWG, LightWave, LDraw, G-code та пакети
  Unity). Файли, які так само належать іншим програмам (`.json`, `.pdf`, `.pdb`, `.nc`, `.tap`, `.g`),
  відкриваються у Fasetka, якщо її вибрати, але за нею не закріплюються.
- File-manager thumbnails (GNOME, KDE and other freedesktop file managers; Windows Explorer).
  / Мініатюри у файлових менеджерах (GNOME, KDE та інші freedesktop; Провідник Windows).
- Tooltips have padding and round corners. "About the file" lists every row in a list that scrolls; a long
  value shows in full, wrapped, in its tooltip.
  / Підказки мають відступи й заокруглені кути. «Про файл» показує всі рядки у списку, що прокручується;
  довге значення видно повністю, з переносами, у підказці.
- Downloads: Windows installer (.exe) and portable .zip; Linux AppImage, .deb, .rpm and .tar.gz;
  macOS .dmg and .zip. On Linux, our own signed apt, dnf and zypper repositories keep Fasetka updated
  with the system: https://fasetka.com/install.html
  / Завантаження: інсталятор Windows (.exe) і portable .zip; Linux AppImage, .deb, .rpm і
  .tar.gz; macOS .dmg і .zip. На Linux наші підписані репозиторії apt, dnf і zypper оновлюють Fasetka
  разом із системою: https://fasetka.com/install.html
