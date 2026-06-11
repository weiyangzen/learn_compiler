# Research: sources/sysprof/src/libsysprof/sysprof-tracer.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-tracer.c`
- Instrument that enables function tracing for spawned programs compiled with `-finstrument-functions` by injecting an `LD_PRELOAD` tracer library.
- Important path: `sysprof_tracer_prepare()` checks for a `SysprofSpawnable` and adds `PACKAGE_LIBDIR"/libsysprof-tracer-" API_VERSION_S ".so"`.
- Integration role: complements sampler-based profiling with explicit entry/exit instrumentation.
- Risks/study notes: only works for spawned targets; otherwise it emits a diagnostic and tracing is unavailable.
