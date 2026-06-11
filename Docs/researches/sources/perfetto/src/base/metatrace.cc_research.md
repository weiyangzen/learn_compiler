# Research: sources/perfetto/src/base/metatrace.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/metatrace.cc`
- Purpose: global metatracing enable/disable state and lock-free record ring buffer management.
- Important symbols: atomics `g_enabled_tags`, `g_enabled_timestamp`; `RingBuffer::{Reset, AppendNewRecord, IsOnValidTaskRunner}`; internal heap-allocated `Delegate`.
- Dependencies: `TaskRunner`, time utilities, thread annotations, `metatrace.h`.
- Integration role: captures lightweight internal tracing records and schedules a read callback once buffer reaches half capacity.
- Risks: on overrun, writers intentionally race into `bankruptcy_record_`; correctness depends on readers respecting iterator protocol and task-runner affinity when enabled.
- Study notes: `Enable` installs read callback/task runner only if currently disabled; `AppendNewRecord` posts at most one pending read task via `read_task_queued_`.
