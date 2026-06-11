# Research: sources/sysprof/src/libsysprof/sysprof-profiler.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-profiler.c`
Purpose: top-level recorder configuration object that owns instruments, optional spawnable, and privilege policy. Important symbols/config: default init adds Linux instrument on Linux plus control-fd instrument unconditionally; `record_async()` constructs a `SysprofRecording`, returns it via `GTask`, then starts it immediately; properties are `"acquire-privileges"` and `"spawnable"`. Dependencies: instrument private constructors, recording internals, GLib object/task APIs. Integration: main user entry point for assembling a profiling session. Risks/study notes: recording begins before `record_async()` returns to the caller; instrument execution order is insertion order and can therefore affect behavior.
