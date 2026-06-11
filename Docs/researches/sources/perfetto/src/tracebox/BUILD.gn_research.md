# Research: sources/perfetto/src/tracebox/BUILD.gn

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/tracebox/BUILD.gn`
- Purpose: GN build target for the standalone `tracebox` executable.
- Configuration: guarded by `assert(perfetto_build_standalone)`; always links tracing service/client components and conditionally adds `traced/probes` and `profiling/perf:traced_perf_main` based on feature flags.
- Integration role: packages multiple applets into one binary for manual or autostart operation.
- Study notes/risk: build composition depends on `enable_perfetto_traced_probes` and `enable_perfetto_traced_perf`, so runtime applet availability varies by build.
