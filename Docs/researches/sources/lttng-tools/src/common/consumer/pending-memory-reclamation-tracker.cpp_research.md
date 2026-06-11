# Research: sources/lttng-tools/src/common/consumer/pending-memory-reclamation-tracker.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/pending-memory-reclamation-tracker.cpp`
- Implements a process-global tracker for user-initiated memory reclamation requests that span multiple streams.
- Important symbols:
  - Global instance `the_pending_memory_reclamation_tracker`.
  - `register_stream()` increments pending count per request token.
  - `stream_completed()` decrements count, sends completion when it reaches zero, and reschedules the channel’s reclaim timer task.
  - `complete_if_no_pending_streams()` handles the zero-stream fast path.
  - `_send_completion_notification()` builds and sends a typed consumer-error message over the error socket.
- Dependencies: consumer stream/channel structs, scheduler, error socket protocol structs, pthread lock guard, unix socket send helper.
- Integration role:
  - Synchronization layer between per-stream asynchronous reclaim completion and sessiond-visible “request complete” notifications.
  - Also resumes suspended periodic reclaim tasks after explicit reclaim commands finish.
- Risks:
  - `_scheduler` and `_error_socket` are nullable and must be initialized first.
  - Token accounting errors can lead to leaked pending entries or premature completion notifications.
  - Completion path reaches back into `stream.chan`; channel lifetime must still be valid.
- Study notes:
  - This is coordination logic, not reclamation logic.
  - The completion notification rides the same error socket channel used for other consumer->sessiond control/error messages.
