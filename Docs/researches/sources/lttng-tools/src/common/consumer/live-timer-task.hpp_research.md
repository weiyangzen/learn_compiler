# Research: sources/lttng-tools/src/common/consumer/live-timer-task.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/live-timer-task.hpp`
- Declares `lttng::consumer::live_timer_task`, a `periodic_task` bound to a single `lttng_consumer_channel`.
- Important symbols/configuration:
  - Constructor captures period and channel reference and builds a descriptive task name with channel name/key/session ID.
  - Copy/move disabled; `_channel` stored by reference.
- Dependencies: `consumer.hpp` and scheduler abstractions.
- Integration role:
  - Scheduling wrapper for the live-beacon logic in `live-timer-task.cpp`.
  - Stored in `lttng_consumer_channel::live_timer_task`.
- Risks:
  - Reference member means channel lifetime must outlive the scheduled task.
  - No local synchronization here; relies on caller/runtime to stop tasks before channel reclamation.
- Study notes:
  - Header is straightforward; real behavioral constraints are in channel teardown and task stopping paths in `consumer.cpp`.
