# Research: sources/sysprof/src/libsysprof/sysprof-perf-event-stream-private.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-perf-event-stream-private.h`
Purpose: ABI-sensitive internal definitions for perf-event record parsing and stream control. Important symbols: packed/aligned structs mirroring kernel `perf_event` payloads (`Fork`, `Comm`, `Mmap`, `Mmap2`, `Callchain`, `Tracepoint`, `Lost`), `SysprofPerfEvent` union, callback typedef, stream constructor/enable/disable. Dependencies: `linux/perf_event.h`, `libdex`, GIO, `sysprof-capture.h` alignment macros. Integration: foundational interface between Linux perf sampling/tracepoints and higher-level instruments. Risk/study note: these layouts must stay synchronized with kernel expectations and requested `sample_type` fields.
