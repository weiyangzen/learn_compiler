# Research: sources/perfetto/src/trace_processor/tables/sched_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/sched_tables.py`
Purpose: schema for kernel scheduling state and wakeup analysis. Important symbols: `SCHED_SLICE_TABLE`, `SPURIOUS_SCHED_WAKEUP_TABLE`, and `THREAD_STATE_TABLE`; both main time-series tables use sorted `ts`, while `THREAD_STATE_TABLE` carries wakeup provenance (`waker_utid`, `waker_id`, `irq_context`) and optional CPU residency. Dependencies: `CPU_TABLE` provides unique CPU identity. Integration role: supplies the canonical scheduler-side execution and blocked/runnable state model, with explicit coupling between running thread states and `sched_slice`. Risks/study notes: wakeup tables mix raw IDs and logical references, so correlation logic matters; `spurious_sched_wakeup.thread_state_id` is an `Int64` rather than a typed table ID, which weakens static schema coupling.
