# bobgfx

**BDK category library — graphics / imaging.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Raster and vector rendering, image I/O, and text rendering engines (FreeType, HarfBuzz live here).

Boundaries: image *formats* live in bobimage; rendering lives here; processing pipelines live in bobmedia. FreeType and HarfBuzz are cross-referenced from bobfont, not duplicated.

## Reference submodules (6)

| Path | Source | Pin |
|---|---|---|
| libs/cairo | https://gitlab.freedesktop.org/cairo/cairo.git | 2b02ee86bd1595c1a354ec676324f7a323189fd3 |
| libs/freetype | https://github.com/freetype/freetype.git | 08398e32e93cc73a31fb4e82928be368ec1e8179 |
| libs/harfbuzz | https://github.com/harfbuzz/harfbuzz.git | 55bf903bbe1ef1410afbb4e7eae613689ac165be |
| libs/openimageio | https://github.com/AcademySoftwareFoundation/OpenImageIO.git | 3c394c7000368a5ca7bf89bb4219fff11d5f500d |
| libs/skia | https://github.com/google/skia.git | 962e008d7fd0484abfbdaee6f9fcbf08990dd2eb |
| libs/stb | https://github.com/nothings/stb.git | 21866938dc8288aec83f31bb02e655a0d3847cd7 |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
