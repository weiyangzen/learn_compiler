# Research: sources/mold/third-party/zstd/zlibWrapper/gzclose.c

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/gzclose.c`
- Purpose: tiny dispatch layer for `gzclose`, split so linkers only pull close support when needed.
- Key symbols/deps: `gzclose(gzFile)` uses `gz_statep` from `gzguts.h` and chooses `gzclose_r` vs `gzclose_w` based on `state.state->mode`; `NO_GZCOMPRESS` removes write-path support.
- Integration/risk/study: relies on the wrapper-specific `gz_statep` union aliasing model; correctness depends on mode values matching `GZ_READ`/write constants defined in `gzguts.h`.
