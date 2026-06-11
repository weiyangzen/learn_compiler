# Research: sources/mold/third-party/zstd/zlibWrapper/gzguts.h

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/gzguts.h`
- Purpose: private internal header for gz* implementation, minimally patched for zstd wrapper use.
- Key symbols/deps: includes `zstd_zlibwrapper.h` instead of plain `zlib.h`; defines `gz_state`, `gz_statep` union, mode/state constants (`GZ_READ`, `LOOK`, `COPY`, `GZIP`), buffer sizing, error helpers, and platform portability macros.
- Integration/risk/study: central ABI contract for `gzlib.c`/`gzread.c`/`gzwrite.c`; the union-based `gz_statep` is the notable wrapper change to avoid strict-aliasing issues, so any future upstream sync must preserve that adaptation.
