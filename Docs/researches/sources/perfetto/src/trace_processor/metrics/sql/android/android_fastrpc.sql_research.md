# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_fastrpc.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_fastrpc.sql`
Purpose: reports FastRPC memory usage and allocation totals by subsystem.

Important symbols/configuration: parses subsystem names from counter names using `SUBSTR`/`RTRIM`; builds timeline stats and allocation stats; final output is repeated `AndroidFastrpcMetric_Subsystem`.

Dependencies/integration: uses `mem.fastrpc[...]` and `mem.fastrpc_change...` counters on regular and thread counter tracks.

Risks: string slicing assumes stable counter name formats; only positive allocation deltas contribute to total alloc size.

Study notes: another name-parsing metric derived directly from counters.
