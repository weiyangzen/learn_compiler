# Research: sources/mold/third-party/zstd/zlibWrapper/gzlib.c

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/gzlib.c`
- Purpose: shared gz file lifecycle/state management for open/seek/error/reporting operations.
- Key symbols/deps: `gz_open`, `gz_reset`, `gzbuffer`, `gzrewind`, `gzseek64`, `gzoffset64`, `gzerror`, `gzclearerr`, `gz_error`; uses low-level file APIs and `inflate`/`deflate` state embedded in `gz_state`.
- Integration/risk/study: this is the common substrate used by both read and write halves; mode parsing includes wrapper-relevant transparent mode and strategy flags, while error-message allocation and LFS/platform branches are the main portability hot spots.
