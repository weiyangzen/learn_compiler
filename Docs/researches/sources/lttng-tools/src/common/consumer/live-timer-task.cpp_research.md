# Research: sources/lttng-tools/src/common/consumer/live-timer-task.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/live-timer-task.cpp`
- Implements the live-session periodic task that checks channel streams and emits live beacons when no consumable data is available.
- Important symbols:
  - Local `check_stream()` uses `pthread_mutex_trylock(&stream.lock)` and inspects `waiting_on_metadata` / `missed_metadata_flush`.
  - `live_timer_task::_run()` holds `the_consumer_data.lock` and `_channel.lock`, skips deleted/error channels, then iterates `channel.get_streams()`.
- Dependencies: consumer core structs, pthread lock helpers, URCU, and the per-stream callback `read_subbuffer_ops.send_live_beacon`.
- Integration role:
  - Timer-side companion to the main data thread; used to keep live viewers progressing even when streams have no payload to consume.
  - Coordinates with metadata wait state to avoid blocking live flushes behind metadata acquisition.
- Risks:
  - Busy retry on `EBUSY` uses `caa_cpu_relax()`; if contention is chronic this becomes spin-heavy.
  - Correctness depends on `waiting_on_metadata`/`missed_metadata_flush` semantics elsewhere.
  - `_run()` assumes `_channel` is still valid and not logically deleted.
- Study notes:
  - This file is intentionally small; the real behavior lives in per-stream `send_live_beacon` callbacks.
  - Compare with monitor/memory-reclaim timer tasks to understand timer-task design style in this subsystem.
