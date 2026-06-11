# Research: sources/lttng-modules/include/instrumentation/events/regmap.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/regmap.h`
- Purpose: Traces regmap register reads/writes, block I/O, cache sync, and cache mode toggles.
- Important symbols/configuration: Event classes `regmap_reg`, `regmap_block`, and `regmap_bool`; `regcache_sync` is mapped as `regmap_regcache_sync`.
- Dependencies/integration: Depends on `regmap_name(map)` and core regmap types; payloads are intentionally small and human-readable.
- Risks/study notes: Low complexity and low version churn make this a good example of standard event-class reuse across related operations.
