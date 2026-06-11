# Research: sources/lttng-tools/src/common/consumer/memory-reclaim-timer-task.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/memory-reclaim-timer-task.hpp`
- Declares `memory_reclaim_timer_task`, a periodic task that reclaims old subbuffers for a channel.
- Important symbols/configuration:
  - Constructor captures `period`, channel reference, and fixed `_age_limit`.
  - Task name includes channel name/key/session ID and age limit in microseconds.
- Dependencies: `consumer.hpp`, scheduler, `<chrono>`.
- Integration role:
  - Stored on `lttng_consumer_channel::memory_reclaim_timer_task`; scheduled/rescheduled by consumer control paths and the pending-reclamation tracker.
- Risks:
  - Reference lifetime requirements mirror other timer tasks.
  - Age limit is immutable after construction; behavior changes require task replacement or external scheduling policy.
- Study notes:
  - Pair with `pending-memory-reclamation-tracker.*` to understand timer suspension/resumption around explicit reclaim requests.
