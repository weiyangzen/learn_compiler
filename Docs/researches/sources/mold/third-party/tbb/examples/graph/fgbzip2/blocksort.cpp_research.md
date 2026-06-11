# Research: sources/mold/third-party/tbb/examples/graph/fgbzip2/blocksort.cpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/blocksort.cpp`
- Purpose: implement bzip2’s block-sorting stage, including fallback suffix sorting for repetitive data and the main Burrows-Wheeler transform sort for normal blocks.
- Important symbols: fallback path (`fallbackSimpleSort`, `fallbackQSort3`, `fallbackSort`); main path (`mainGtU`, `mainSimpleSort`, `mainQSort3`, `mainSort`); public entrypoint `BZ2_blockSort(EState*)`.
- Dependencies/integration: operates on `EState` buffers and constants from `bzlib_private.hpp`; called from `BZ2_compressBlock` in `compress.cpp`; uses assertion/logging macros and shared CRC/randomization-related constants.
- Integration role: fills `ptr`/`arr1` with sorted suffix order and computes `origPtr`, which downstream compression uses to emit the BWT primary index.
- Risks/study notes: heavily macro-ized legacy code, so control flow is dense and easy to misread; many internal sanity checks rely on `AssertH`; fallback selection is budget/work-factor driven, not automatic by content alone; memory aliasing assumptions are important because `arr1`, `arr2`, `block`, `ptr`, and `quadrant` overlap.
