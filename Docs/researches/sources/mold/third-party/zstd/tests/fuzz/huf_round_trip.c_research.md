# Research: sources/mold/third-party/zstd/tests/fuzz/huf_round_trip.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/huf_round_trip.c`
- Purpose: HUF property fuzzer that builds a Huffman table from the input, compresses with it, and verifies decompression round-trips.
- Key symbols/config: `adjustTableLog()`, histogram via `HIST_count()`, `HUF_buildCTable_wksp()`, `HUF_writeCTable_wksp()`, `HUF_readDTableX1/X2_wksp()`, and 1X/4X encode/decode paths.
- Dependencies/integration: depends on internal HUF/HIST/BMI2 helpers and fuzz producer flags; caps payload size to 256 KiB to limit work.
- Risks/study notes: RLE and size-`<=1` inputs are skipped early, so this target is focused on nontrivial Huffman-table cases. X2 table parsing falls back to X1 when it hits `ZSTD_error_tableLog_tooLarge`, which is deliberate compatibility coverage.
