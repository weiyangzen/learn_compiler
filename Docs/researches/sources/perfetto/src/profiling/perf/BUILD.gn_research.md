# Research: sources/perfetto/src/profiling/perf/BUILD.gn

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/perf/BUILD.gn`
- Purpose: build graph for the perf sampling producer (`traced_perf`), its main library pieces, tests, and dependencies.
- Important symbols/config: targets `traced_perf`, `traced_perf_main`, `producer`, `common_types`, `unwinding`, `regs_parsing`, `proc_descriptors`, `producer_unittests`; guarded by `assert(enable_perfetto_traced_perf)`.
- Dependencies/integration: wires perf profiling against tracing service IPC, unwindstack, proto targets, tracefs, and tests/fuzzer GN templates.
- Risks/study notes: `assert_no_deps` gate forbids accidental Abseil linkage in some standalone/generator builds; dependency structure shows `producer` as the main integration node.
