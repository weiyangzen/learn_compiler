# Research: sources/mold/third-party/zstd/tests/invalidDictionaries.c

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/invalidDictionaries.c`
- Purpose: negative test that malformed dictionary blobs must be rejected by both compression and decompression dictionary constructors.
- Important symbols/configuration: hard-coded `invalidRepCode` fixture; `dictionary` struct/table; `ZSTD_createCDict(..., 1)` and `ZSTD_createDDict(...)` must both return `NULL`.
- Dependencies/integration: depends only on public `zstd.h`; acts as a focused API-level regression test.
- Risks/study notes: returns distinct codes `1` and `2` depending on which constructor wrongly accepted the data, which is useful for pinpointing regressions quickly.
