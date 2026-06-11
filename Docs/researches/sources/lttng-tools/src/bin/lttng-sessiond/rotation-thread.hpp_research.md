# Research: sources/lttng-tools/src/bin/lttng-sessiond/rotation-thread.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/rotation-thread.hpp`

Purpose: declaration of the rotation management thread and its timer queue interface.

Important symbols/configuration:
- `enum class rotation_thread_job_type { SCHEDULED_ROTATION, CHECK_PENDING_ROTATION }`.
- `rotation_thread` methods:
  - `launch_thread()`
  - `shutdown()`
  - `subscribe_session_consumed_size_rotation()`
  - `unsubscribe_session_consumed_size_rotation()`
- Private members:
  - reference to timer queue,
  - reference to `notification_thread_handle`,
  - quit pipe,
  - notification channel,
  - eventfd for subscription change wakeups,
  - poll set.

Dependencies:
- `notification-thread.hpp`, `session.hpp`, `common/eventfd.hpp`, `common/pipe.hpp`, internal notification channel type.

Integration role:
- Encapsulates rotation logic behind a small, thread-oriented API used by timer/session management code.

Risks:
- Public subscribe/unsubscribe APIs assume caller holds the session lock, but that precondition is only implicit from the `.cpp`.
- Thread object lifetime is external; `launch_thread()` hands execution to `lttng_thread` infrastructure without extra readiness handshake.

Study notes:
- Pair this header with the `.cpp` to understand why both timer jobs and notification subscriptions are needed.
