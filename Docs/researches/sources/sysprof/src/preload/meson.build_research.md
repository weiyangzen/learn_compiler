# Research: sources/sysprof/src/preload/meson.build

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/preload/meson.build`
- Meson rules for building the preload shared libraries used by profiling/tracing injection.
- Important outputs: `sysprof-memory-<api>`, `sysprof-speedtrack-<api>`, and `sysprof-tracer-<api>`; dependencies include GLib, `libsysprof-capture`, `libunwind`, and optional `libdl`.
- Study note: these artifacts are installed shared libraries and are the runtime pieces later injected via `LD_PRELOAD`.
