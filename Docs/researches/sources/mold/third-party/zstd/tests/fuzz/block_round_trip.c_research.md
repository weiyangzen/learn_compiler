# Research: sources/mold/third-party/zstd/tests/fuzz/block_round_trip.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/block_round_trip.c`
- Purpose: fuzz target for compressing one raw block and immediately decompressing it, asserting size/data round-trip.
- Key symbols/config: `roundTripTest()`, persistent `cctx`/`dctx`, reusable `cBuf`/`rBuf`, and optional third-party sequence-producer hooks via `FUZZ_SEQ_PROD_SETUP/TEARDOWN`.
- Dependencies/integration: uses `ZSTD_compressBegin_advanced()` + `ZSTD_compressBlock()` and `ZSTD_decompressBlock()`, plus fuzz helpers and parameter generation infrastructure.
- Risks/study notes: treats `ZSTD_compressBlock()` returning `0` as incompressible/raw and copies the input through manually; input is capped to `ZSTD_BLOCKSIZE_MAX`, so it exercises block semantics rather than full-frame behavior.
