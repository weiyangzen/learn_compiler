# Research: sources/lttng-ust/src/common/ringbuffer/vatomic.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/ringbuffer/vatomic.h`
- Purpose: wraps URCU atomics behind ringbuffer-specific helpers for values whose access mode depends on buffer synchronization policy.
- Important symbols: `union v_atomic`, `v_read`, `v_load`, `v_set`, `v_store`, `v_add`, `v_inc`, `_v_dec`, `v_cmpxchg`.
- Dependencies/configuration: assumes `config->sync != RING_BUFFER_SYNC_PER_CPU` for all exposed operations in this file; uses `urcu/uatomic.h`.
- Integration role: used throughout frontend/backend code for commit counters, offsets, and statistics without hard-coding atomic primitives at call sites.
- Risks: assertions document that these helpers are not valid for per-CPU sync mode; callers must pick the right primitive and memory order.
- Study notes: despite the union comment mentioning atomic vs non-atomic access, this header currently exposes the shared-buffer side; look for separate fast-path handling for per-CPU mode elsewhere.
