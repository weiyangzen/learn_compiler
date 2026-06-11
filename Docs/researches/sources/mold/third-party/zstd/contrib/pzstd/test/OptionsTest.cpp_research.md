# Research: sources/mold/third-party/zstd/contrib/pzstd/test/OptionsTest.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/test/OptionsTest.cpp`
- Purpose: unit coverage for CLI parsing semantics and derived output naming.
- Important symbols/deps: defines `operator==` and stream printer for `Options`; tests valid/invalid combinations, verbosity interactions, test mode, checksum flags, stdin defaults, and unsupported argument handling. Uses gtest.
- Risks/study notes: these tests encode the intended CLI contract very explicitly, including edge cases like `--` handling and multi-file verbosity lowering. They are the best spec for parser behavior visible in this subset.
