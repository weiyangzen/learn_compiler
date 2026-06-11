# Research: sources/mold/third-party/zstd/tests/paramgrill.c

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/paramgrill.c`
- Purpose: large standalone benchmark/optimizer for zstd compression parameters, capable of single-run benchmarking, level-table generation, and constrained hill-climbing optimization.
- Important symbols/configuration: core types `paramValues_t`, `constraint_t`, `winnerInfo_t`, `memoTable_t`; conversion helpers `pvalsToCParams`/`cParamsToPVals`; benchmarking path `BMK_benchMemInvertible`; optimization path `climbOnce`, `optimizeFixedStrategy`, `optimizeForSize`; extensive CLI parsing for `--optimize=`, `--zstd=`, `--display=`, `-S`, `-T`, `-B`, `-D`.
- Dependencies/integration: pulls in many test/bench internals (`util.h`, `timefn.h`, `benchfn.h`, `benchzstd.h`, `datagen.h`, `xxhash.h`, `zstd_internal.h`) plus `ZSTD_STATIC_LINKING_ONLY`; this is tightly coupled to zstd’s internal benchmarking ecosystem.
- Risks/study notes: very stateful and heuristic-driven, with many globals (`g_*`) and platform/resource assumptions. Best study order is CLI parsing -> parameter mapping -> benchmark wrapper -> optimizer/memoization. It is both a test tool and a tuning research harness, not production library code.
