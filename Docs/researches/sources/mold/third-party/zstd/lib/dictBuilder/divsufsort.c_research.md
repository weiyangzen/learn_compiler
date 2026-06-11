# Research: sources/mold/third-party/zstd/lib/dictBuilder/divsufsort.c

Source group: `group-007441-6747c767982e`
Grouped report: `Docs/researches/groups/group-007441-6747c767982e_research.md`

## `sources/mold/third-party/zstd/lib/dictBuilder/divsufsort.c`
Purpose: bundled libdivsufsort-lite implementation for suffix-array construction and Burrows-Wheeler Transform generation.

Important symbols/configuration:
- Compile-time knobs: `ALPHABET_SIZE`, `SS_INSERTIONSORT_THRESHOLD`, `SS_BLOCKSIZE`, stack sizes.
- Major internal phases:
  - substring sorting: `sssort()`, `ss_mintrosort()`, insertion/heapsort/merge helpers.
  - tandem-repeat sorting: `trsort()`, `tr_introsort()`, `trbudget_t`.
  - type-B* handling: `sort_typeBstar()`.
  - suffix/BWT construction: `construct_SA()`, `construct_BWT()`, `construct_BWT_indexes()`.
- Public APIs: `divsufsort()` and `divbwt()`.

Dependencies:
- local `divsufsort.h`.
- standard `assert`, `stdio`, `stdlib`.
- Optional `LIBBSC_OPENMP` sections for parallel substring sorting.

Integration role:
- Used by legacy dictionary-building code in `zdict.c` for full suffix sorting.
- Also exposes BWT generation with optional secondary indexes.

Risks:
- Dense macro-heavy algorithm with many negative-value markers (`~x`) encoded inside arrays; easy to break during modification.
- Uses `int` indices throughout, so very large inputs are structurally limited.
- OpenMP path changes work partitioning and buffer ownership; parallel behavior depends on compile flags.
- Correctness relies on numerous invariants asserted only in debug builds.

Study notes:
- This is standalone algorithmic infrastructure rather than zstd-specific logic.
- The type A / B / B* partitioning and rank-copy phases (`tr_copy`, `tr_partialcopy`) are the core to understand if tracing suffix order generation.
