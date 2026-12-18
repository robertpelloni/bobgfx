# bobgfx Builder Prompt

> **Provenance — read first.** Robert (Dec 18, 2026) directed that this
> program's builder prompts follow the **bob prompt #1** pattern, same as
> btk's. That canonical text was searched for on Dec 18, 2026 — workspace
> files, saved memory and past conversations, and GitHub code search across
> robertpelloni's repositories — and **was not located**. It is NOT
> reproduced, paraphrased, or substituted here. The slot below stays
> reserved for it, exactly as in the btk builder prompt.

## BASE PROMPT SLOT — BOB PROMPT #1

[NOT LOCATED as of 2026-12-18 — awaiting Robert's canonical text. Do not
improvise a substitute and call it bob prompt #1.]

## Project build instructions (Robert, Dec 18, 2026)

You are building **bobgfx** — the graphics/imaging category library of the b[lib]
family, under the same pattern as blib and btk.

1. **Combine the category.** Take each library under `libs/` as reference,
   extract what is best in it, unify overlapping ideas into one
   implementation per idea, and bring the result into the family under the
   family naming — the improve/mix/rename treatment Robert gave his own
   toolkit line.
2. **Port to the major languages, simultaneously** — C, C++, Rust, Go, C#,
   Java, TypeScript, Python — one language-neutral core contract,
   per-language shells, and a parity matrix kept current in the same
   commits as the code. blang is the language layer this work targets.
3. **These are the libs for the other software eventually.** bobgfx is part
   of the standard library layer the whole stack builds on: generic first,
   standalone, reusable, minimal-assumption — never shaped around a single
   consumer.
4. **Licences are load-bearing.** Record provenance per component: source
   library, pin, licence, and what was taken (idea, behaviour, or code
   where permitted). Absorption never means licence-stripping.
5. **Honesty of state; working rhythm** — the same rules as the btk builder
   prompt: verified facts distinct from claims, tests asserting real
   behaviour, commit and push when automated checks pass, stop and report
   on any failure.
6. **Stabilization gate.** Combining work in this repo follows the gate
   Robert set Dec 18: library/tooling (btk/blib) and language (blang)
   stabilize first.

---

## Build instructions — added Dec 18, 2026 (documentation only; no build run)
## Toolchain
CMake (FreeType, OpenImageIO), Meson + Ninja (HarfBuzz, cairo); Skia is the special case — it builds with GN + Ninja and depot_tools, and is provisioned separately. stb is header-only.

## Build order (against the pinned references)
1. `libs/stb` — headers, verify via its tests. 2. `libs/freetype` (CMake). 3. `libs/harfbuzz` (Meson, configured against the built FreeType). 4. `libs/cairo` (Meson). 5. `libs/openimageio` (CMake, against system image libs — the format codecs themselves live in bobimage). 6. `libs/skia` last and separately (GN flow).

## Entry points
FreeType/OpenImageIO: `cmake -S . -B build -G Ninja`. HarfBuzz/cairo: `meson setup build && ninja -C build`. Skia: `python3 tools/git-sync-deps && gn gen out/Static && ninja -C out/Static`.

## Verification a builder runs first
1. Pin audit against .gitmodules and registry §8. 2. Each library's own tests green. 3. Golden-image verification: shape and rasterize a reference string with FreeType + HarfBuzz, render via cairo, and pixel-diff against a stored golden — font rendering differences are expected across versions, so the diff tolerance and the reason for it get recorded, not silently accepted.

**Standing constraints on any future build:** the pinned references are
read-only inputs — never edit inside a submodule; all combined code lands in
this repo's own tree. Licences are load-bearing: record provenance per
component before absorbing anything. Any failure stops and is reported;
nothing is claimed built on the strength of a command merely having run —
verification output is the evidence.
