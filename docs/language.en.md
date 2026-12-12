# Interface language

> Українською: [`language.md`](language.md).

Fasetka speaks English, Ukrainian, French, German, Spanish, Italian, Dutch, Polish, Portuguese (Portugal and Brazil), Finnish, Swedish, Norwegian (Bokmål), Japanese, Korean, Simplified Chinese, Thai and Arabic, and you can add any other language yourself, with one text file and
without rebuilding the program.

## Switch the language

At the right end of the status bar (the bottom of the window) is the current language's name, e.g.
"English ⌃". Click it for the list of every language the program found, each in its own name. The choice
applies at once and is remembered.

The first time, the program takes the first of the system's languages it knows, else English.

From the command line, for one run only: `fasetka --lang uk`. The languages found, and what in them was not
accepted: `fasetka --lang list`.

## Add your own language

1. Take the template `fasetka.pot` from the `language/` folder next to the program (on Linux after
   installing: `/usr/local/share/fasetka/language/`) and save a copy as `<code>.po`: `de.po`, `pl.po`,
   `pt_BR.po`.
2. Open it in Poedit, Lokalize or any text editor. At the top fill in:
   - `Language:` the language code;
   - `Language-Native:` the language's name in itself ("Deutsch", "Polski"), as it appears in the list;
   - `Plural-Forms:` your language's plural rule (Poedit fills it in; for Polish:
     `nplurals=3; plural=(n==1 ? 0 : n%10>=2 && n%10<=4 && (n%100<10 || n%100>=20) ? 1 : 2);`).
3. Translate each `msgstr`. The English is in the `#. en:` line above it. An empty `msgstr` means "show the
   English", so you can translate a part at a time.
4. Put the file in the **user's** `language` folder, which needs no administrator rights:
   - Linux: `~/.local/share/Fasetka/Fasetka/language/`
   - Windows: `%APPDATA%\Fasetka\Fasetka\language\`
   - macOS: `~/Library/Application Support/Fasetka/Fasetka/language/`

   or in `language/` next to the program. Restart Fasetka and the language is in the list.

### Things to know

- **Keep `%s`, `%d`, `%llu` as they are, in the same order.** A translation where they differ is not used:
  the English is shown instead and `--lang list` says so. A broken line cannot crash the program.
- **Numbers and dates** are in the file too: `locale.decimal` (comma or point), `locale.thousands` (between
  thousands), `time.month_1…12`, `time.date_order` (`dm` for "12 Nov", `md` for "Nov 12", or a pattern of `m`, `d` and
  text of its own: `md日` gives 11月12日, `d. m` gives 12. Nov.).
- **Letters.** The built-in font has Latin (with Polish, Czech, Turkish, Hungarian and Romanian letters) and
  Cyrillic. If your language needs another script (Greek, Georgian, Arabic, CJK), put a `<code>.ttf`
  (TrueType or OpenType) next to the `.po`. Only use a font from a source you trust: the program reads it
  like any of its own files. Missing letters are listed in the log at startup. Japanese, Korean and Chinese
  ship this way: `ja.ttf`, `ko.ttf`, `zh_CN.ttf` (Noto Sans, cut down by `tools/make-cjk-fonts.py`), read
  only when that language is chosen.
- Thai and Arabic bring a font too (`th.ttf`, `ar.ttf`, Noto Sans, `tools/make-complex-fonts.py`), and text
  with their letters is laid out with HarfBuzz: Thai marks above and below letters, joined Arabic letters, right
  to left for Arabic and Hebrew words (file names included). With Arabic the whole interface is mirrored: the
  panel on the right, labels aligned right; the 3D view and the search field stay as they are. Thai is written
  without spaces between words, so `th.po` has a zero-width space (U+200B) between words: a line may break there.
- Other right-to-left languages (Hebrew, Persian) get the mirrored interface by their code (`he`, `fa`, `ur`),
  but their own font with OpenType layout has to be added in `TextShaper.cpp`; Indic scripts are not supported yet.
- Keys that English no longer has (a translation from an older version) do no harm: they are skipped.

## For developers

An interface string is an `X(Name, "group.key")` line in `src/ui/Strings.h` and an entry with that key in
`language/en.po`, and a translation in every complete language (`COMPLETE` in `tools/gen-pot.py`). Then `tools/gen-pot.py` updates the template; `ctest` (the
`language_files` test) checks that the keys in the code and in the files match, that translations keep
English's `%…`, and that the template is current. A branch that still adds strings the old way (a
`{"…", "…"}` table row) is moved over by `tools/strings-to-po.py`.
