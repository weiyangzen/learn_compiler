# Research: sources/mold/third-party/zstd/lib/dictBuilder/fastcover.c

Source group: `group-007441-6747c767982e`
Grouped report: `Docs/researches/groups/group-007441-6747c767982e_research.md`

## `sources/mold/third-party/zstd/lib/dictBuilder/fastcover.c`
Purpose: implements `FASTCOVER`, a hashed approximation of cover training that trades exact d-mer grouping for faster frequency counting and parameter search.

Important symbols/configuration:
- `FASTCOVER_ctx_t`: corpus metadata, offsets, hash-frequency table, `d`, `f`, and acceleration parameters.
- `FASTCOVER_hashPtrToIndex()`: hashes 6- or 8-byte d-mers via zstd compression internals into a `2^f` frequency table.
- `FASTCOVER_accel_t` and `FASTCOVER_defaultAccelParameters[]`: map `accel` levels to reduced finalize-sample percentage and skipped d-mers.
- `FASTCOVER_computeFrequency()`: scans only training samples, counting hashed d-mers with optional skipping.
- `FASTCOVER_selectSegment()` / `FASTCOVER_buildDictionary()`: same broad pipeline as cover, but segment uniqueness is tracked with a `U16` array indexed by hash.
- Public entry points: `ZDICT_trainFromBuffer_fastCover()`, `ZDICT_optimizeTrainFromBuffer_fastCover()`.

Dependencies:
- Shared helpers from `cover.h`.
- zstd internals including `zstd_compress_internal.h` for `ZSTD_hash6Ptr()` / `ZSTD_hash8Ptr()`.
- `pool.h`, `threading.h`, `zdict.h`.

Integration role:
- Default modern dictionary trainer in this subset; `zdict.c`’s top-level `ZDICT_trainFromBuffer()` routes to fastCover optimization.
- Reuses cover’s best-result coordination and dictionary shrink-selection.

Risks:
- Hash collisions are inherent; quality depends on `f`, and the frequency model is approximate rather than exact.
- `segmentFreqs` is `U16`; very high repetition within a segment could overflow the per-hash occurrence counter.
- Only supports `d == 6` or `8`, unlike generic cover.
- Uses global `g_displayLevel`, so not independently reentrant.

Study notes:
- The key simplification versus `cover.c` is removing the suffix-array/d-mer-ID stage and replacing it with hashed frequency bins.
- `accel` changes both training scan sparsity and how many training samples participate in final dictionary finalization.
