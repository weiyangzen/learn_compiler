# Research: sources/mold/third-party/zstd/contrib/recovery/recover_directory.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/recovery/recover_directory.c`
- Purpose: utility to split a concatenation of zstd frames into separate recovered files, intended for archives such as `zstd -r`.
- Important symbols/deps: `readFile()` scans the entire input using `ZSTD_findFrameCompressedSize()`, tracks `frames` and `maxFrameSize`; main loop resets one `ZSTD_DCtx` per recovered file and streams via `ZSTD_decompressStream()`.
- Risks/study notes: reads the entire compressed file into memory up front, which can be expensive for large archives. Output filenames are zero-padded using frame count width, and a single-frame input is treated as a usage error rather than a trivial pass-through.
