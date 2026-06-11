# Research: sources/sysprof/src/sysprof/sysprof-scheduler.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-scheduler.c`
Purpose: Implements a singleton low-priority `GSource` that runs queued tasks in ~1ms quanta once per frame interval.
Important symbols/configuration: `SysprofScheduler` stores a `GQueue`, cached monitor refresh `interval`, and monotonically increasing `last_handler_id`; `get_interval()` derives scheduling interval from the fastest monitor refresh rate; callbacks returning `TRUE` are requeued with `ready_time = current + interval`.
Dependencies/integration: Uses GTK/GDK monitor APIs plus GLib sources/queues; intended to smooth background work across multiple open documents.
Risks/study notes: Source lifetime is global singleton state; callback fairness is coarse FIFO-with-requeue; removal linearly scans queue; interval math assumes `gdk_monitor_get_refresh_rate()` units match the conversion formula.
