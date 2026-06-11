# Research: sources/mold/third-party/tbb/examples/graph/fgbzip2/bzlib_private.hpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/bzlib_private.hpp`
- Purpose: internal header for the bundled bzip2 implementation, defining private types, constants, macros, stream state structures, and internal function declarations.
- Important symbols: primitive typedefs (`Int32`, `UInt32`, `UChar`), assertion/logging macros, allocation macros `BZALLOC`/`BZFREE`, codec constants (`BZ_MAX_ALPHA_SIZE`, `BZ_N_GROUPS`, `BZ_N_OVERSHOOT`), compression state `EState`, decompression state `DState`, and bitstream/BWT helper macros.
- Dependencies/integration: included by all codec source files; bridges public API types from `bzlib.hpp` to internal implementation details like MTF tables, CRC, randomization tables, and decode tables.
- Integration role: central contract for the internal codec implementation; almost every other `fgbzip2` source file depends on its layout and macros.
- Risks/study notes: many macros capture a local `strm`/`s` variable name convention, so refactoring is brittle; `nullptr` compatibility hack under `BZ_NO_STDIO` shows this is portability-oriented legacy code rather than type-safe modern C++; struct layouts are large and mutation-heavy.
