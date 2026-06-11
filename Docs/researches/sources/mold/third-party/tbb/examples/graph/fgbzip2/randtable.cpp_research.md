# Research: sources/mold/third-party/tbb/examples/graph/fgbzip2/randtable.cpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/randtable.cpp`
- Purpose: define the static randomization table used for legacy bzip2 block randomization support.
- Important symbols: global `Int32 BZ2_rNums[512]`.
- Dependencies/integration: referenced through `BZ_RAND_*` macros in `bzlib_private.hpp`; decode paths still use it when reading randomized legacy blocks.
- Study notes: compressor side in this subset no longer emits randomized blocks, so this table primarily preserves backward-compatible decompression behavior.
