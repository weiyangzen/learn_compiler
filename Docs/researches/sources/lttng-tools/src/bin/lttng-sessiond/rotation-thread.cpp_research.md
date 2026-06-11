# Research: sources/lttng-tools/src/bin/lttng-sessiond/rotation-thread.cpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/rotation-thread.cpp`

Purpose: implements automatic session rotation management, combining timer-queued jobs and notifications from the internal notification channel.

Important symbols/configuration:
- `rotation_thread_timer_queue`: mutex-protected job list plus wakeup pipe.
- `rotation_thread_job` types:
  - `SCHEDULED_ROTATION`
  - `CHECK_PENDING_ROTATION`
- `rotation_thread_enqueue_job()`: deduplicates `(job_type, session)` jobs, acquires a session ref, enqueues, and nudges wakeup pipe.
- `check_session_rotation_pending_on_consumers()`: polls UST/kernel consumer sockets to see whether the archived trace chunk still exists remotely.
- `check_session_rotation_pending()`: stops one-shot pending timer, checks completion, resets rotation state, notifies notification thread on completion, or rearms timer.
- `rotation_thread` constructor:
  - creates quit pipe,
  - opens notification channel to `lttng_session_daemon_notification_endpoint`,
  - polls quit pipe, timer queue pipe, notification channel socket, and a local eventfd used to flush queued notifications after subscribe/unsubscribe replies.
- `_handle_notification()` only accepts `LTTNG_CONDITION_TYPE_SESSION_CONSUMED_SIZE`; it validates that the trigger matches the session’s internal `rotate_trigger`, rotates, then resubscribes to the next threshold.
- `subscribe_session_consumed_size_rotation()` creates a hidden notify trigger with session credentials and registers it through the notification thread.

Dependencies:
- `cmd_rotate_session`, session locking, timers, notification-thread commands, consumer query APIs, trace chunk APIs, UST/kernel orchestrators.
- `lttng_notification_channel_*` APIs.

Integration role:
- Coordinates scheduled rotation, size-trigger rotation, and completion tracking across consumer daemons.

Risks:
- `launch_session_rotation()` logs “successfully launched” only via caller path, but its local `else` branch logs “aborted” on `LTTNG_OK`; that branch looks logically inverted/unreachable.
- Job queue wakeup pipe overflow is treated as survivable, so long bursts can delay processing.
- Notification handling assumes only session-consumed-size notifications arrive on this channel; any other condition type is fatal.

Study notes:
- The eventfd for subscription changes is a workaround for notification-channel semantics: command replies and notifications can interleave, so poll wakeups do not imply one-message granularity.
- `CHECK_PENDING_ROTATION` is about remote consumer drain, not about trigger evaluation.
