# Research: sources/mold/third-party/zstd/tests/fuzz/raw_dictionary_round_trip.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/raw_dictionary_round_trip.c`
- Purpose: fuzz round-trip compression/decompression using a raw-content dictionary or raw prefix, then abort on size/content mismatch.
- Important symbols:
  - `roundTripTest(...)` sets random compression params via `FUZZ_setRandomParameters`, disables checksum, then alternates between `ZSTD_CCtx_refPrefix_advanced()` / `ZSTD_CCtx_loadDictionary_advanced()` and matching decode-side APIs.
  - Global `cctx` / `dctx` are reused across invocations unless `STATEFUL_FUZZING` is off.
- Dependencies: `fuzz_helpers.h`, `zstd_helpers.h`, `fuzz_data_producer.h`, `fuzz_third_party_seq_prod.h`, plus Zstd advanced dictionary APIs.
- Integration role: exercises raw-dictionary code paths and decoder symmetry under randomized parameterization; also validates small-destination behavior by shrinking `compressBound()` by one byte after checksum removal.
- Risks:
  - Dictionary bytes are taken from the same fuzz input split as payload, so failures may conflate malformed dictionary and malformed data paths.
  - Context reuse means state-reset bugs are intentionally exposed, but can complicate reproductions if `STATEFUL_FUZZING` differs.
- Study notes: the test explicitly covers both load-method variation and prefix-vs-dictionary behavior, which is important because those paths have different lifetime/reference semantics.
