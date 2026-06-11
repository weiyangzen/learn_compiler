# Research: sources/lttng-tools/src/bin/lttng-sessiond/session.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/session.hpp`

Purpose: public internal definition of `ltt_session`, session list locking semantics, ref wrapper types, and session-related utility APIs.

Important symbols/configuration:
- `ASSERT_SESSION_LIST_LOCKED()` uses `session_trylock_list()` as an assertion probe.
- `ltt_session_list`: mutex, condition variable, `next_uuid`, intrusive list head.
- `ltt_session` fields cover:
  - identity/name/hostname,
  - orchestrators and consumer output,
  - lock/refcount,
  - snapshot/live/output flags,
  - rotation timers and state,
  - current/archive trace chunks,
  - notifier arrays,
  - base path override,
  - new config objects:
    - `user_space_domain`, `kernel_space_domain`
    - agent domains (`jul_domain`, `log4j_domain`, `log4j2_domain`, `python_domain`)
  - private `_channels_with_pending_reclaim` set.
- RAII reference aliases:
  - `locked_ref`, `ref`, `const_locked_ref`, `const_ref`
- Accessors:
  - `get_domain()`, `get_agent_domain()`, orchestrator getters
  - static lookup helpers returning refs/locked refs
  - pending reclaim set methods.
- Exception type `session_not_found_error` carries original query parameter (name or id).

Dependencies:
- Consumer/orchestrator/domain/snapshot/trace chunk infrastructure, dynamic arrays, non-copyable reference helper.

Integration role:
- Defines the central session object used across sessiond threads and command handlers.

Risks:
- Many methods rely on caller-held locks but enforce only through assertions.
- `get_domain()` maps agent domain classes back to `user_space_domain`, while agent-specific data lives in separate `agent_domain` members; callers must choose the correct accessor.
- The session list lock protects more than the list itself, as documented in comments; misuse can cause cross-session races during app synchronization.

Study notes:
- This header explains the locking model better than the `.cpp`.
- The coexistence of legacy session fields and newer config-domain objects is important when tracing data flow into `save.cpp` and rotation/notification code.
