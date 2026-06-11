# Research: sources/mold/third-party/zstd/lib/dictBuilder/cover.c

Source group: `group-007441-6747c767982e`
Grouped report: `Docs/researches/groups/group-007441-6747c767982e_research.md`

## `sources/mold/third-party/zstd/lib/dictBuilder/cover.c`
Purpose: implements the original `COVER` dictionary-training algorithm for zstd, including corpus preprocessing, d-mer frequency analysis, segment selection, dictionary assembly, parameter search, and optional dictionary shrinking/selection.

Important symbols/configuration:
- `COVER_ctx_t`: training/test split metadata, sample offsets, suffix/frequency tables, `dmerAt` map, and `d`.
- `COVER_map_t`: fixed-size open-addressing hash map used to track active d-mers inside a sliding segment window.
- `stableSort()`: portability wrapper over `qsort_r` / `qsort_s` / `mergesort` / fallback `qsort`, with global `g_coverCtx` on platforms lacking comparator context.
- `COVER_ctx_init()`: validates corpus size and split, builds a partial suffix array over training bytes, groups equal d-mers, and converts the suffix array into per-d-mer frequencies.
- `COVER_selectSegment()`: sliding-window scorer over an epoch; selects the highest-value segment and zeroes covered d-mer frequencies.
- `COVER_buildDictionary()`: cycles through epochs, copies chosen segments from the end of `dictBuffer`, then caller finalizes with `ZDICT_finalizeDictionary()`.
- Public entry points: `ZDICT_trainFromBuffer_cover()`, `ZDICT_optimizeTrainFromBuffer_cover()`.
- Threaded tuning support: `COVER_best_*`, `COVER_tryParameters()`, `POOL_*`.

Dependencies:
- zstd internals: `zdict.h`, `zstd_internal.h`, `bits.h`, `mem.h`.
- threading/pool: `threading.h`, `pool.h`.
- C library sorting/allocation/time APIs.

Integration role:
- Core “exact” cover trainer used directly and as a baseline/helper for fastCover selection flows.
- Shares finalized dictionary construction through `ZDICT_finalizeDictionary()`.
- Optimization mode evaluates `(k,d)` combinations, optionally in parallel, and picks the dictionary minimizing compressed test size.

Risks:
- `COVER_map_t` never resizes; comments explicitly note it will loop forever if undersized, so correctness relies on sizing from `k - d + 1`.
- Uses global mutable state (`g_displayLevel`, and `g_coverCtx` on some platforms), which is not reentrant across concurrent independent trainings.
- 32-bit indexing caps sample corpus size and assumes a contiguous allocation model.
- Split-point logic requires at least 5 training samples and 1 test sample; edge datasets fail early.
- Platform-specific sort behavior matters for stability/tie-breaking.

Study notes:
- The memory reuse trick is important: after grouping, `ctx->suffix` becomes `ctx->freqs`.
- Segment scores count each d-mer once per segment and each sample once per d-mer frequency group.
- `COVER_selectDict()` adds the shrink-dictionary heuristic by finalizing smaller variants and checking regression against total compressed size.
