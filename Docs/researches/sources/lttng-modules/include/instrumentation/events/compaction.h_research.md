# Research: sources/lttng-modules/include/instrumentation/events/compaction.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/compaction.h`
- Purpose: Exposes compaction tracepoints for isolate and migrate phases in the MM compaction path.
- Important symbols/configuration: `compaction_isolate_template` is reused for migrate/freepage events; `mm_compaction_migratepages` has four incompatible signatures depending on kernel version and vendor backports.
- Dependencies/integration: Uses `struct compact_control` and `struct list_head` only where needed; the `LTTNG_TRACEPOINT_EVENT_CODE_MAP` branch computes failed migrations in probe-side code when old kernels do not pass explicit success counts.
- Risks/study notes: The main risk is semantic mismatch across kernels, because “migrated” and “failed” are reconstructed differently by branch; review this file together with kernel compaction tracepoint prototypes when debugging missing or miscounted fields.
