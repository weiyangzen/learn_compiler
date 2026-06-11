# Research: sources/perfetto/src/trace_processor/importers/perf/perf_event.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_event.h`
Purpose: mirrors the Linux perf userspace ABI types, flags, and enums using fixed-width C++ types. Important symbols: `perf_event_attr`, `perf_event_header`, record-type enums (`PERF_RECORD_*`), sample-format flags, misc flags, read-format flags, callchain contexts, auxtrace types, and AUX flags. Dependencies/integration: nearly every perf importer file depends on these raw layouts and constants. Risks/study notes: this file is ABI-critical and layout-sensitive; parsing code assumes the in-memory struct definitions match on-disk encoding and native endianness.
