# Research: sources/mold/third-party/zstd/contrib/seekable_format/tests/Makefile

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/tests/Makefile`
- Purpose: build-and-run test harness for the seekable-format implementation.
- Important symbols/deps: builds `seekable_tests` against the contrib compressor/decompressor objects and `libzstd.a`, then executes it in `make test`.
- Risks/study notes: warning set is stricter than the examples. The test executable itself is the primary validation logic.
