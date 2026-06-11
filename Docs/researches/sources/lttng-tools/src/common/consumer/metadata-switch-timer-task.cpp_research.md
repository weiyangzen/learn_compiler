# Research: sources/lttng-tools/src/common/consumer/metadata-switch-timer-task.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/metadata-switch-timer-task.cpp`
- Implements the periodic metadata switch/request timer for UST metadata.
- Important symbols:
  - `metadata_switch_timer_task::_run()` checks `_channel.switch_timer_error`, then calls `lttng_ustconsumer_request_metadata(..., true, 1)`.
  - On failure, permanently sets `_channel.switch_timer_error = 1`.
- Dependencies: UST consumer metadata request path plus consumer channel state.
- Integration role:
  - Periodically asks sessiond for metadata so metadata streams can advance even without direct producer activity.
- Risks:
  - No recovery path after `switch_timer_error` is set.
  - Relies on comments in header: must not take locks also used during timer stop to avoid deadlocks.
- Study notes:
  - This is one of the simplest timer tasks; the actual protocol work is delegated to `lttng_ustconsumer_request_metadata`.
