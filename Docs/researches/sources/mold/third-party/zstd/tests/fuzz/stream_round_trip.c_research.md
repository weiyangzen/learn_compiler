# Research: sources/mold/third-party/zstd/tests/fuzz/stream_round_trip.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/stream_round_trip.c`
- Purpose: fuzz streaming compression/decompression round trips with randomized input/output chunk boundaries and flush/end action sequences.
- Important symbols:
  - Shared globals: `cctx`, `dctx`, persistent `cBuf`/`rBuf`, `bufSize`.
  - `compress()` randomizes `ZSTD_e_flush`, `ZSTD_e_end`, `ZSTD_e_continue`, including a null-input/null-output probe path and occasional context reset/reparameterization after frame end.
  - `decompress()` optionally propagates compressor `ZSTD_c_maxBlockSize` into `ZSTD_d_maxBlockSize`.
- Dependencies: fuzz helpers, `zstd_helpers.h`, data producer, sequence producer hooks.
- Integration role: strong coverage of streaming API state transitions, multi-frame behavior inside one logical fuzz case, and compatibility between streamed encode and decode.
- Risks:
  - `neededBufSize = ZSTD_compressBound(size) * 15` is intentionally generous because repeated flush/end patterns can heavily expand output.
  - `decompress()` asserts `ret == 0` on each stream call, so this target expects input to consist of complete frame units from its own compressor path.
- Study notes: this is the streaming analogue of `simple_round_trip.c`, but with far more state-machine surface and frame-boundary churn.
