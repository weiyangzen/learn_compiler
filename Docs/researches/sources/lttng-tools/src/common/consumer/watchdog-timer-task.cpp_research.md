# Research: sources/lttng-tools/src/common/consumer/watchdog-timer-task.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/watchdog-timer-task.cpp`
- Implements the buffer-stall watchdog task for UST channels and sessiond notification of reclaimed owner IDs.
- Important symbols:
  - `notify_sessiond_about_reclaimed_owner_ids()` serializes a header, fixed payload, and vector of `uint32_t` owner IDs over the error socket.
  - `stall_watchdog_timer()` calls `lttng_ustconsumer_fixup_stalled_channel()` and sends owner-reclaim notifications on success.
  - `watchdog_timer_task::_run()` and `watchdog_timer_task::run()` wrap the helper; `run()` can also un-boost the period once no owners are observed.
- Dependencies: UST consumer fixup logic, protected socket, scheduler base class, set/vector serialization helpers.
- Integration role:
  - Operational recovery mechanism for stalled channel owners plus a feedback path to sessiond.
  - `run()` supports synchronous/manual execution in addition to periodic scheduling.
- Risks:
  - Multi-part socket send is not transactional; truncation/errors after header send can leave peer-side framing issues unless protocol handles it robustly.
  - Assumes non-metadata channels and a valid error socket.
  - Boost/unboost state is guarded in `run()` but not in `_run()`, so scheduling behavior depends on caller path.
- Study notes:
  - This file is protocol-heavy: most of the code is notification framing rather than stall detection itself.
  - The distinction between periodic `_run()` and explicit `run()` matters.
