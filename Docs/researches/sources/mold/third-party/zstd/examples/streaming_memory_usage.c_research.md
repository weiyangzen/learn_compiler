# Research: sources/mold/third-party/zstd/examples/streaming_memory_usage.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/streaming_memory_usage.c`
- Purpose/role: diagnostic example that estimates and prints compression/decompression stream memory usage across levels, optionally constraining `windowLog` parsed by `readU32FromChar()`. Uses static-linking-only APIs like `ZSTD_createCCtxParams()`, `ZSTD_estimateCStreamSize_usingCCtxParams()`, and `ZSTD_estimateDStreamSize_fromFrame()`.
- Risks/study notes: it intentionally forces “max memory” cases by omitting pledged source size and by decoding frames without stored decompressed size. This is a tuning/inspection tool, not a codec example; the study value is in how parameter objects and estimator APIs line up with actual `ZSTD_sizeof_*()` results.
