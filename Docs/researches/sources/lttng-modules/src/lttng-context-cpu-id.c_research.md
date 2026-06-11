# Research: sources/lttng-modules/src/lttng-context-cpu-id.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-cpu-id.c`
- Purpose: records the CPU that reserved the event buffer slot.
- Important symbols: `cpu_id_record()` uses `ctx->priv.reserve_cpu`; `cpu_id_get_value()` uses `smp_processor_id()`.
- Dependencies/integration: standard static context-field registration; integer CTF type is `int`.
- Risks/study notes: record path intentionally prefers the reserved CPU from ring-buffer context rather than recomputing it.
