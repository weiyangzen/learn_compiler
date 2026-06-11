# Research: sources/mold/third-party/zstd/contrib/seqBench/Makefile

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seqBench/Makefile`
- Purpose: build script for `seqBench`, a small sequence-generation/compression experiment.
- Important symbols/deps: compiles against `libzstd.a`, program helpers (`benchfn`, `timefn`, `datagen`, `util`), and `xxhash`.
- Risks/study notes: strong warning flags are enabled, but there are no tests or install rules. This is clearly an experimental developer tool.
