# Research: sources/lttng-tools/include/lttng/health-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/health-internal.hpp`
Purpose: internal thread-health tracking primitives and protocol structs. Important symbols: progress-state bit encodings (`HEALTH_POLL_VALUE`, `HEALTH_CODE_VALUE`), `health_state`, TLS `health_state`, inline helpers for poll entry/exit, code progress, error flagging, plus registration/check APIs. Dependencies: time compatibility, pthreads, URCU list/TLS/uatomic, public health API. Integration role: low-level producer side of daemon health monitoring, maintaining per-thread progress counters and flags. Risks/study notes: inline helpers rely on parity/assert invariants for state transitions; misuse can silently skew health reporting or trigger assertions in debug builds.
