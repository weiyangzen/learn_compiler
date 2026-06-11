# Research: sources/mold/lib/crc32.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/crc32.cc`
- Purpose: parallel CRC32 computation and CRC-forging helper used for generating chosen trailing CRCs.
- Important symbols: `crc32_solve`, `compute_crc32`; shard size 1 MiB.
- Dependencies/integration: uses `zlib` `crc32`/`crc32_combine`; referenced from `lib.h`.
- Risks/study notes: `crc32_solve` relies on CRC polynomial algebra and assumes appending 4 bytes is acceptable for target file format; comments mention use for `--separate-debug-file`.
