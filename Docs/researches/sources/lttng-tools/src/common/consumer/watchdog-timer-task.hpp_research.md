# Research: sources/lttng-tools/src/common/consumer/watchdog-timer-task.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/watchdog-timer-task.hpp`
- Declares `watchdog_timer_task`, a periodic task for stalled-buffer remediation.
- Important symbols/configuration:
  - Constructor stores channel reference, error socket reference, and original period.
  - `boost_period()` temporarily shortens the task period and marks `_is_boosted`.
  - `run()` performs a guarded synchronous watchdog pass.
- Dependencies: `consumer.hpp`, scheduler, `std::atomic`.
- Integration role:
  - Stored in `lttng_consumer_channel::stall_watchdog_timer_task`; supports both scheduled and ad hoc triggering.
- Risks:
  - Header declares adaptive period behavior, but coordination with external scheduler timing is implicit.
  - Reference lifetime requirements are the same as other timer tasks.
- Study notes:
  - Pair with the `.cpp` to see how boosted periods are reset only when `observed_count == 0`.
