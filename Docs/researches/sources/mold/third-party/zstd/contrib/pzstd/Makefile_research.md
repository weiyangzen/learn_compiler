# Research: sources/mold/third-party/zstd/contrib/pzstd/Makefile

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/Makefile`
- Purpose: standalone build/test/install logic for the deprecated `pzstd` parallel frontend and its gtest-based unit tests.
- Important symbols/deps: builds `pzstd` against `../../lib/libzstd.a` and `../../programs`; supports `debug`, `asan`, `tsan`, `ubsan`, 32-bit variants, googletest bootstrap via `git clone`, and round-trip tests. Uses generated `.d` dependency files.
- Risks/study notes: test builds fetch googletest from the network at build time, which is brittle for hermetic/offline builds. The project opts into deprecated zstd APIs and suppresses warnings accordingly.
