# Research: sources/mold/third-party/zstd/zlibWrapper/gzread.c

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/gzread.c`
- Purpose: gz read path with auto-detection of gzip vs raw copy, patched to also recognize zstd frames through the wrapper-backed `inflate`.
- Key symbols/deps: `gz_load`, `gz_avail`, `gz_look`, `gz_decomp`, `gz_fetch`, `gz_skip`, `gz_read`, plus public `gzread`, `gzfread`, `gzgetc`, `gzungetc`, `gzgets`, `gzdirect`, `gzclose_r`.
- Integration/risk/study: `gz_look` explicitly treats `0x28 0xB5` as a zstd header alongside gzip magic, so higher layers can keep using gz APIs while decompression backend switches underneath; buffer choreography around `gzungetc`, partial headers, and EOF/error transitions is where behavior regressions are most likely.
