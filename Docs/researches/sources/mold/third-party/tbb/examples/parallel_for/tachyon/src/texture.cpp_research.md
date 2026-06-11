# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/texture.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/texture.cpp`
- Purpose: Defines procedural and image-based texture functions plus texture-system initialization.
- Key symbols: `standard_texture`, `image_cyl/sphere/plane_texture`, `grit_texture`, `checker_texture`, `cyl_checker_texture`, `wood_texture`, `marble_texture`, `gnoise_texture`; noise support via `NoiseMatrix`, `InitNoise()`, `Noise()`, and `InitTextures()`.
- Dependencies/integration: Relies on `texture`/`ray`/`vector`/`color` from `types.hpp`, geometry helpers like `xyztocyl`/`xyztospr`, `ImageMap`, `ResetImages`, and shared C RNG state via `rand()`.
- Risks/study notes: Texture functions ignore `ry` in many cases and use global `rand()`, which is not thread-safe/deterministic under parallel renderers; `InitNoise()` appears intended to wrap edges, but the self-assignment logic is subtle and worth verifying when studying correctness.
