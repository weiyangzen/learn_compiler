# Research: sources/mold/third-party/zstd/contrib/match_finders/zstd_edist.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/match_finders/zstd_edist.c`
- Purpose: experimental edit-distance-based match finder that generates `ZSTD_Sequence` entries by diffing a dictionary against source bytes.
- Important symbols/deps: recursive Myers-style core in `ZSTD_eDist_diag()` / `ZSTD_eDist_compare()`; heuristics keyed by `ZSTD_EDIST_SNAKE_*` and `ZSTD_EDIST_EXPENSIVE_THRESH`; post-processing in `ZSTD_eDist_combineMatches()` and `ZSTD_eDist_convertMatchesToSequences()`. Depends on `zstd_edist.h`, `mem.h`, `qsort`, and zstd custom allocators.
- Risks/study notes: heavy recursion and O(ND)-style worst cases make it unsuitable for large inputs; comments explicitly say it underperformed real zstd match finding. `useHeuristics` is accepted by the public API but ignored at the entrypoint, since `ZSTD_eDist_genSequences()` hardcodes `1` in the call to `ZSTD_eDist_compare()`.
