# Research: sources/mold/third-party/zstd/contrib/seekable_format/examples/seekable_decompression_mem.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/seekable_decompression_mem.c`
- Purpose: in-memory variant of the seekable decompression example.
- Important symbols/deps: reads the whole file into `buffIn`, then uses `ZSTD_seekable_initBuff()` and the same offset-based decompression loop.
- Risks/study notes: hardcodes `MAX_FILE_SIZE` at 8 MiB, explicitly “for demo purposes,” so it is not a general solution.
