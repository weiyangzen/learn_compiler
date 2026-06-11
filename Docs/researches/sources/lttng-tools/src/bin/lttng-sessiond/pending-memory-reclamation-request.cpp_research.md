# Research: sources/lttng-tools/src/bin/lttng-sessiond/pending-memory-reclamation-request.cpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/pending-memory-reclamation-request.cpp`

Purpose: implementation of a registry for channel memory reclamation requests that complete asynchronously after one or more consumer daemons report completion.

Important symbols/configuration:
- Private class `pending_memory_reclamation_request` stores:
  - request token,
  - retained `ltt_session::ref`,
  - channel name,
  - completion/cancellation callbacks,
  - expected vs completed consumer count,
  - completion gate (`_completion_allowed`) to enforce message ordering,
  - aggregate failure bit.
- `invoke_completion_callback()` removes the channel from the session’s pending set, then calls completion callback with `!_any_failed`.
- `create_request()`:
  - requires session lock (`ASSERT_LOCKED(session._lock)`),
  - adds channel to pending reclaim set,
  - creates request with completion initially disallowed,
  - uses scope-exit rollback on failure.
- `allow_completion()` and `consumer_completed()` can race safely through the registry mutex; callback execution occurs after releasing `_lock`.
- `cancel_request()` removes request and runs cancellation callback.

Dependencies:
- `session.hpp` pending reclaim bookkeeping.
- `common/error.hpp` logging macros.
- `lttng::make_scope_exit`.

Integration role:
- Mediates between synchronous client command handling and later consumer-daemon acknowledgements.

Risks:
- `invoke_cancellation_callback()` asserts the session lock is held, but `cancel_request()` does not acquire it before calling the method. That is a visible lock-contract mismatch and likely a bug.
- `consumer_completed()` increments count without upper-bound checks; duplicate consumer completions would be accepted and may complete early if upstream misbehaves.

Study notes:
- The “completion disallowed until initial reply is sent” rule is the core design constraint.
- Compare with `ltt_session::_channels_with_pending_reclaim` in `session.cpp/hpp`.
