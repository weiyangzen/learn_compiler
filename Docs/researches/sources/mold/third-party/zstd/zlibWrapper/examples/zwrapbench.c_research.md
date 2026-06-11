# Research: sources/mold/third-party/zstd/zlibWrapper/examples/zwrapbench.c

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/examples/zwrapbench.c`
- Purpose: standalone benchmark CLI comparing native zstd, zstd streaming, native zlib, and the zlib wrapper in both fresh-context and context-reuse modes.
- Key symbols/deps: `BMK_benchMem`, `BMK_benchCLevel`, `BMK_loadFiles`, `BMK_benchFiles`, `main`; depends on zstd (`ZSTD_*`), zlib-wrapper entrypoints (`ZWRAP_*`), file helpers from `util.h`, timing helpers from `timefn.h`, synthetic data via `RDG_genBuffer`, and integrity checks via `XXH64`.
- Integration/risk/study: exercises ABI compatibility claims of `zstd_zlibwrapper.h` under realistic `deflate`/`inflate` usage, including dictionary and reset flows; global toggles (`ZWRAP_useZSTDcompression`, `ZWRAP_setDecompressionType`) are process-wide and non-thread-safe, and throughput logic assumes one-thread CLI execution.
