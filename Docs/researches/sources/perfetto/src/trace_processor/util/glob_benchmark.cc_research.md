# Research: sources/perfetto/src/trace_processor/util/glob_benchmark.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/glob_benchmark.cc`
Purpose: benchmarks `GlobMatcher` against SQLite’s `sqlite3_strglob` on real-ish slice strings loaded from `/tmp/slice_strings`. Important pieces are `BM_Glob`, `BM_SqliteGlob`, fixed representative patterns, and rate counters `str/s` and `s/str`. Integration role: performance comparison harness rather than production logic. Risks/study notes: benchmark depends on an external non-repo dataset and skips with error if missing; results are sensitive to that workload and not hermetic.
