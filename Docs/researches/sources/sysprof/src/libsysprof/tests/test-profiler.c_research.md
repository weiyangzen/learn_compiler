# Research: sources/sysprof/src/libsysprof/tests/test-profiler.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-profiler.c`
- End-to-end profiling CLI that assembles a `SysprofProfiler`, adds many instruments, optionally configures a spawned subprocess, and records until interrupted.
- Important configuration: options for memory tracing, tracer vs sampler, D-Bus monitors, GNOME Shell proxying, symbol bundling, power profile, GJS trace FD export, and subprocess-output capture of `/proc/zoneinfo`.
- Integration role: broadest orchestration example in the manifest, covering writer creation, async record lifecycle, diagnostics monitoring, signal-driven stop, and trace-FD consumption.
- Risks/study notes: mixes many optional features and external dependencies; `bundle_symbols` is declared as `gboolean` but option type is `G_OPTION_ARG_STRING`, which is suspicious from a source-review perspective.
