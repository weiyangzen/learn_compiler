# Research: sources/lttng-modules/include/instrumentation/events/lock.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/lock.h`
- Purpose: Lockdep-backed tracing for lock acquisition, release, contention, and acquisition completion.
- Important symbols/configuration: Entire file is gated by `CONFIG_LOCKDEP`; `lock_acquire` emits a packed `flags` field derived from `trylock` and `read`, while `lock_contended` and `lock_acquired` need `CONFIG_LOCK_STAT`.
- Dependencies/integration: Depends on `linux/lockdep.h` and `struct lockdep_map`; records lock names and lockdep object addresses rather than raw lock implementation details.
- Risks/study notes: If lockdep is disabled, these events disappear entirely; study this file alongside kernel config, not just source presence.
