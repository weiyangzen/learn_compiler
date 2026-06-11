# Research: sources/mold/third-party/zstd/tests/fuzz/dictionary_stream_round_trip.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/dictionary_stream_round_trip.c`
- Purpose: streaming-compression round-trip fuzzer with dictionaries/prefixes and randomized chunk boundaries and stream actions.
- Key symbols/config: `makeOutBuffer()`, `makeInBuffer()`, `compress()`, global reusable buffers/contexts, and random use of `ZSTD_e_continue`, `ZSTD_e_flush`, and `ZSTD_e_end`.
- Dependencies/integration: uses advanced CCtx/DCtx dictionary APIs and fuzz-generated parameters; disables checksum to permit smaller-than-`compressBound()` outputs.
- Risks/study notes: worst-case output allocation is large (`ZSTD_compressBound(size) * 15`) because repeated flush/end actions can inflate output; compressor resets mid-loop when a frame ends, so multi-frame behavior is part of what this target explores.
