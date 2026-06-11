# Research: sources/perfetto/include/perfetto/ext/base/metatrace_events.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/metatrace_events.h`
Purpose: defines stable metatrace tag, event, and counter IDs plus matching name tables. Important symbols/config: `Tags`, macro lists `PERFETTO_METATRACE_EVENTS` and `PERFETTO_METATRACE_COUNTERS`, generated `Events`, `Counters`, `kEventNames`, and `kCounterNames`. Integration role: this is explicit ABI for trace interpretation; comments warn IDs must only be appended, never reordered. Study note: many IDs are marked unused but retained for backward compatibility.
