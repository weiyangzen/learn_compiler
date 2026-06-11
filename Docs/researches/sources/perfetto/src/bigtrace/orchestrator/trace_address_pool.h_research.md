# Research: sources/perfetto/src/bigtrace/orchestrator/trace_address_pool.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/orchestrator/trace_address_pool.h`
- Purpose: declaration of the trace-address pool abstraction.
- Important symbols/config: stores `trace_addresses_`, `trace_addresses_lock_`, and `running_queries_`.
- Dependencies/integration: independent helper used by orchestrator worker threads.
- Risks/study notes: API is intentionally small; understanding `running_queries_` invariants is necessary before modifying scheduling behavior.
