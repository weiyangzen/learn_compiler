# Research: sources/mold/third-party/zstd/contrib/seqBench/seqBench.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seqBench/seqBench.c`
- Purpose: experimental tool that generates sequences from an input file, compresses using explicit sequence APIs, then validates by decompressing.
- Important symbols/deps: uses static-linking-only APIs `ZSTD_sequenceBound()`, `ZSTD_generateSequences()`, `ZSTD_CCtx_setParameter(..., ZSTD_c_blockDelimiters, ZSTD_sf_explicitBlockDelimiters)`, and `ZSTD_compressSequences()`.
- Risks/study notes: minimal error handling and no cleanup; it is a prototype. It passes `inBufSize` as output capacity to `ZSTD_compressSequences()`, which works only if the compressed output fits there; the separately allocated `compressBound`-sized `outBuf` makes the mismatch notable.
