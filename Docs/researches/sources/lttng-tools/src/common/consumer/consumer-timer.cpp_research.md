# Research: sources/lttng-tools/src/common/consumer/consumer-timer.cpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-timer.cpp`
- Purpose: starts/stops scheduler-backed periodic tasks for metadata switching, live mode, channel monitoring, stall watchdogs, and memory reclamation.
- Important symbols/configuration: `is_userspace_consumer()` gates metadata switching to UST consumers; each `consumer_timer_*_start` allocates a specific task object and schedules it; `the_channel_monitor_pipe` is a process-global atomic FD used by monitor timer tasks.
- Dependencies: depends on concrete timer task classes (`live_timer_task`, `memory_reclaim_timer_task`, `metadata_switch_timer_task`, `monitor_timer_task`, `watchdog_timer_task`), `protected_socket`, the scheduler, and global consumer type/state.
- Integration role: this file is the thin orchestration layer between channel configuration and the asynchronous scheduler infrastructure that executes recurring maintenance work.
- Risks: stop functions assume the corresponding task pointer is non-null in some cases (`consumer_timer_switch_stop`, `consumer_timer_monitor_stop`, `consumer_timer_stall_watchdog_stop`, `consumer_timer_memory_reclaim_stop`); callers must enforce lifecycle correctness. Memory reclaim period is derived heuristically as `max(max_age/2, DEFAULT_MINIMAL_MEMORY_RECLAIM_TIMER_PERIOD_MS)`, so tuning lives here.
- Study notes: the implementation is intentionally small because task logic lives in dedicated task classes; this file mostly captures creation conditions and scheduling cadence.
