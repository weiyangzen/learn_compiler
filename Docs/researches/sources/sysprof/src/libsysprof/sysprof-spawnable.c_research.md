# Research: sources/sysprof/src/libsysprof/sysprof-spawnable.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-spawnable.c`
Purpose: mutable launch descriptor for subprocesses profiled by Sysprof. Important symbols/config: stored argv/env/cwd/fd mappings, `sysprof_spawnable_spawn()`, `take_fd()`, `add_trace_fd()`, `add_ld_preload()`, and launcher flag accessors. Dependencies: GLib subprocess launcher/env APIs, memfd helper, POSIX fd ops. Integration: attached to `SysprofProfiler`/`SysprofRecording` to spawn the target process and optionally inject trace FDs or preload libraries. Risks/study notes: comment for `set_starting_fd()` says default is 2, but `init` starts at 3; `sysprof_spawnable_spawn()` defaults cwd to the user home directory if unset; `take_fd()` can remap arbitrary child FDs and transfers ownership to the launcher.
