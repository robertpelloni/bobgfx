# bobgfx

**bobgfx — the graphics/imaging category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/stb | nothings/stb | 21866938dc8288aec83f31bb02e655a0d3847cd7 |
| libs/freetype | freetype/freetype | 08398e32e93cc73a31fb4e82928be368ec1e8179 |
| libs/harfbuzz | harfbuzz/harfbuzz | 55bf903bbe1ef1410afbb4e7eae613689ac165be |
| libs/cairo | https://gitlab.freedesktop.org/cairo/cairo.git | 2b02ee86bd1595c1a354ec676324f7a323189fd3 |
| libs/skia | google/skia | 962e008d7fd0484abfbdaee6f9fcbf08990dd2eb |
| libs/openimageio | AcademySoftwareFoundation/OpenImageIO | 3c394c7000368a5ca7bf89bb4219fff11d5f500d |

cairo has no GitHub home; pinned at its canonical freedesktop GitLab.
