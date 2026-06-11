# Research: sources/mold/third-party/zstd/lib/dictBuilder/zdict.c

Source group: `group-007441-6747c767982e`
Grouped report: `Docs/researches/groups/group-007441-6747c767982e_research.md`

## `sources/mold/third-party/zstd/lib/dictBuilder/zdict.c`
Purpose: central dictionary-building/finalization implementation for zstd. It contains legacy dictionary training, entropy-table generation, finalized dictionary layout creation, and the high-level default trainer dispatch.

Important symbols/configuration:
- Size heuristics/constants: `MINRATIO`, `ZDICT_MAX_SAMPLES_SIZE`, `ZDICT_MIN_SAMPLES_SIZE`, `NOISELENGTH`, `DICTLISTSIZE_DEFAULT`.
- Public utility/error APIs: `ZDICT_isError()`, `ZDICT_getErrorName()`, `ZDICT_getDictID()`, `ZDICT_getDictHeaderSize()`.
- Legacy training path:
  - `ZDICT_count()`: fast common-prefix length.
  - `dictItem`, `ZDICT_analyzePos()`, `ZDICT_tryMerge()`, `ZDICT_insertDictItem()`.
  - `ZDICT_trainBuffer_legacy()`, `ZDICT_trainFromBuffer_unsafe_legacy()`, `ZDICT_trainFromBuffer_legacy()`.
  - Uses `divsufsort()` on the full sample corpus plus a noisy guard band.
- Entropy/header path:
  - `ZDICT_countEStats()`, `ZDICT_analyzeEntropy()`.
  - `ZDICT_finalizeDictionary()`: writes zstd dictionary magic + dict ID, entropy tables, optional zero padding for repcodes, and content.
  - `ZDICT_addEntropyTablesFromBuffer_advanced()` / public wrapper.
- Default trainer:
  - `ZDICT_trainFromBuffer()` initializes `ZDICT_fastCover_params_t` and calls `ZDICT_optimizeTrainFromBuffer_fastCover()`.

Dependencies:
- zstd entropy/compression internals: `fse.h`, `huf.h`, `zstd_internal.h`, `zstd_compress_internal.h`, `xxhash.h`, `bits.h`.
- local `divsufsort.h`.
- standard memory/file/time headers.

Integration role:
- This is the dictionary builder entry layer exposed to callers.
- `cover.c` and `fastcover.c` depend on `ZDICT_finalizeDictionary()` to transform raw extracted content into a proper zstd dictionary with entropy tables and repcodes.
- Preserves older legacy training algorithm alongside fastCover.

Risks:
- Legacy path depends on a “noisy guard band” invariant; wrapper code allocates extra bytes specifically to satisfy that assumption.
- Many heuristics are hard-coded (`MINMATCHLENGTH`, `LLIMIT`, selectivity/min repetition rules); behavior is data-dependent and not obviously tunable externally.
- Uses internal/deprecated compression APIs for entropy-stat collection (`ZSTD_compressBegin_usingCDict_deprecated`, `ZSTD_compressBlock_deprecated`), which tightly couples this file to zstd internals.
- Dictionary finalization may truncate content to fit header + content into destination capacity.

Study notes:
- Understand the finalized dictionary layout: header, entropy tables, optional zero padding, then content at the end.
- The modern default path is fastCover optimization; the large legacy block remains for older API compatibility and alternate training behavior.
