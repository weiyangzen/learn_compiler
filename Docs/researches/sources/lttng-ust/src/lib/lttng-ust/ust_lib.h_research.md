# Research: sources/lttng-ust/src/lib/lttng-ust/ust_lib.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/ust_lib.h`
Purpose: tracepoint provider definition for shared-library lifecycle metadata. Important symbols: provider `lttng_ust_lib`, events `load`, `build_id`, `debug_link`, `unload`; deps: `<lttng/tracepoint.h>`, generated `<lttng/tracepoint-event.h>`. Integration role: schema for emitting library base address, path, size, build ID, debug-link CRC/name, and unload notifications; risk/study note: `ip` is intentionally marked unused in fields, so it is carried for callsite consistency rather than payload output.
