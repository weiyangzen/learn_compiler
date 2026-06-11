# Research: sources/lttng-modules/include/instrumentation/events/rcu.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/rcu.h`
- Purpose: Comprehensive RCU tracing for utilization markers, grace periods, preempted readers, dyntick state, callback lifecycle, batching, torture tests, and barriers.
- Important symbols/configuration: Large config matrix under `CONFIG_RCU_TRACE`; many events branch on whether kernels use `gp_seq` vs `gpnum`, whether dyntick state is passed as `int`, `atomic_t`, or omitted, and whether callback queue accounting includes `qlen_lazy`.
- Dependencies/integration: Depends on many RCU internals and kernel config flavors (`TREE_RCU`, `PREEMPT_RCU`, `TREE_PREEMPT_RCU`); when tracing is disabled, the header provides no-op `trace_rcu_*` macros to preserve call sites.
- Risks/study notes: This file is both ABI- and config-sensitive. The no-op fallback macros are part of the interface contract, so trace availability must be reasoned from config as much as from code.
