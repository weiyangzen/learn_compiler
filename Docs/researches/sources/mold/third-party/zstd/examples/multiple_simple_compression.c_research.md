# Research: sources/mold/third-party/zstd/examples/multiple_simple_compression.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/multiple_simple_compression.c`
- Purpose/role: demonstrates reusing one `ZSTD_CCtx` and large shared input/output buffers across many whole-file compressions. The `resources` struct centralizes `fBuffer`, `cBuffer`, their capacities, and `cctx`; `createResources_orDie()` scans argv to size them from the largest input.
- Risks/study notes: memory sizing is based on max file size across inputs, so peak memory is bounded by the largest file but every file is still fully loaded. `compressFile_orDie()` uses fixed compression level `1` via `ZSTD_compressCCtx()`, making this mainly a context-reuse example rather than parameter-tuning example.
