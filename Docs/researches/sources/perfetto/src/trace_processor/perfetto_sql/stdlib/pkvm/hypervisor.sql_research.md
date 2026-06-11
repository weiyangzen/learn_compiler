# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pkvm/hypervisor.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pkvm/hypervisor.sql`
- Purpose: expose CPU hypervisor-entry slices as `pkvm_hypervisor_events`. Key fields come from `slice`, `cpu_track`, and `extract_arg(..., 'hyp_enter_reason')`; filtering is `slice.category = 'pkvm_hyp'`. Integration: normalizes pKVM tracepoints into a typed view for downstream metrics. Risk/study note: coverage depends on category naming and optional arg presence; unknown reasons become `NULL`.
