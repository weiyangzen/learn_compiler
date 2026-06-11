# Research: sources/mold/third-party/zstd/tests/longmatch.c

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/longmatch.c`
- Purpose: compression stress test aimed at provoking long-match handling crashes/segfaults.
- Important symbols/configuration: sets a small `windowLog=18` with custom chain/hash/search/minMatch/targetLength/strategy; fills a buffer with identical prefix/suffix plus random middle data; repeatedly compresses until `toCompress = 1<<33`.
- Dependencies/integration: depends on `mem.h` and `ZSTD_STATIC_LINKING_ONLY`; uses streaming `ZSTD_compressStream` and `ZSTD_flushStream`.
- Risks/study notes: this is primarily a crash-finder, not a correctness test, since it never decompresses or validates output. Randomized block sizes mean failures may be seed/host dependent.
