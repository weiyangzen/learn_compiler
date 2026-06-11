# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/parse.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/parse.cpp`
Text scene-file parser for Tachyon’s custom format. It builds textures in `textable`, parses scene setup and object records with many `Get*` helpers, converts degrees to radians for transformed triangle files, and emits geometry only through the public API (`rt_*`). Depends heavily on `api.hpp`, `FILE*`/`fscanf`, and parser-local `RotMat`. Risks: minimal syntax/error recovery, fixed-size name buffers, no robust bounds checks for texture table growth or file tokens, and case-insensitive token matching is hand-rolled.
