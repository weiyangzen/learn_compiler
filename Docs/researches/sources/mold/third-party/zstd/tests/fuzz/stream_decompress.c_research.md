# Research: sources/mold/third-party/zstd/tests/fuzz/stream_decompress.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/stream_decompress.c`
- Purpose: fuzz streaming decompression with randomized input chunking and output buffer behavior.
- Important symbols/configuration:
  - Global `ZSTD_DStream *dstream`.
  - `makeOutBuffer()` may produce zero-sized outputs and null `dst`; `makeInBuffer()` may produce zero-sized/null inputs while advancing the external source cursor.
  - Randomly enables `ZSTD_d_stableOutBuffer`.
- Dependencies: static-linking-only `zstd.h`, fuzz helpers, data producer.
- Integration role: targets state-machine robustness in `ZSTD_decompressStream()`, especially partial I/O and stable-output-buffer semantics.
- Risks:
  - The function uses `goto error` for any decompression error or invalid stable-buffer state, so it is crash-resistance oriented rather than correctness oriented.
  - Global `seed` is declared but unused.
- Study notes: the interesting coverage here is not successful decode, but exercising odd buffer schedules that ordinary callers rarely use.
