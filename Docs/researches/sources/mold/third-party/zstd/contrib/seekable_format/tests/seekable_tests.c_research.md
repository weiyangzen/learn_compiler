# Research: sources/mold/third-party/zstd/contrib/seekable_format/tests/seekable_tests.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/tests/seekable_tests.c`
- Purpose: unit/integration tests for the seekable format API, including corruption/non-hang regressions.
- Important symbols/deps: tests simple round-trip, seek table accessors, malformed small inputs, empty-string magic header, and repeated offset-based reads via `ZSTD_seekable_initAdvanced()` with custom buffered callbacks.
- Risks/study notes: the “does not hang” cases encode past bug regressions and are high-value study points for decompressor robustness. The custom callback test also checks that forward-only small reads do not reread unnecessary input.
