# Research: sources/mold/third-party/zstd/lib/dictBuilder/cover.h

Source group: `group-007441-6747c767982e`
Grouped report: `Docs/researches/groups/group-007441-6747c767982e_research.md`

## `sources/mold/third-party/zstd/lib/dictBuilder/cover.h`
Purpose: declares shared types and helper APIs for the cover/fastCover trainers.

Important symbols/configuration:
- `COVER_best_t`: synchronization + best-result accumulator for parameter search threads.
- `COVER_segment_t`: `[begin,end)` plus `score` for selected segments.
- `COVER_epoch_info_t`: epoch count/size returned by `COVER_computeEpochs()`.
- `COVER_dictSelection_t`: owned dictionary buffer plus resulting compressed-size metric.
- Declared helpers: `COVER_computeEpochs()`, `COVER_warnOnSmallCorpus()`, `COVER_checkTotalCompressedSize()`, `COVER_sum()`, `COVER_best_*()`, `COVER_selectDict()` and error/free helpers.

Dependencies:
- `threading.h` for mutex/cond types.
- `mem.h` for `U32`, `BYTE`.
- `zdict.h` for parameter structs.

Integration role:
- Shared contract between `cover.c` and `fastcover.c`.
- Exposes the dictionary-selection layer used after raw segment extraction.

Risks:
- Ownership is manual: `COVER_selectDict()` results must be released with `COVER_dictSelectionFree()`.
- Thread-safety guarantee is conditional on zstd being compiled with multithreaded support.

Study notes:
- This header is the main bridge showing that fastCover reuses cover’s epoching, best-result coordination, and final shrink-selection logic.
