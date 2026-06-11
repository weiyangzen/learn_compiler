# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/speedometer_3.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/speedometer_3.sql`
Purpose: same role as the 2.1 module but for Speedometer 3’s different mark structure.

Important symbols/configuration: `_chrome_speedometer_3_measure_name` enumerates expected benchmark measures; `_chrome_speedometer_3_iteration_slice` parses `iteration-*` slice names and validates numeric suffixes; `chrome_speedometer_3_measure` joins measure slices into enclosing iteration slices by timestamp containment; `chrome_speedometer_3_iteration` computes suite totals, geomean, and score `1000.0 / geomean`; renderer-main lookup synthesizes `-start` events from known measure names.

Dependencies: `slice`, `thread_track`, `cast_int!`, `blink.user_timing`.

Integration role: canonicalizes Speedometer 3 traces for the wrapper module.

Risks/study notes: iteration assignment is interval-containment based, so malformed overlapping iteration slices would misassociate measures; renderer-thread inference again assumes a single relevant track.
