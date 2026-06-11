# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-events.c

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-events.c`
- Purpose: central registry and lifecycle manager for sessions, event notifier groups, events, enablers, counters, and event/context enum registration.
- Important symbols: global `sessions` and `event_notifier_groups`; creation/destruction paths (`lttng_session_create`, `lttng_session_destroy`, `lttng_event_notifier_group_create`, `..._destroy`); event allocation/freeing (`lttng_ust_event_alloc`, `lttng_ust_event_free`); enabler synchronization (`lttng_sync_event_list`, `lttng_session_sync_event_enablers`, `lttng_event_notifier_group_sync_enablers`).
- Matching logic: event names are formatted as `provider:event`; enablers support exact-name and star-glob matching, optional exclusions, loglevel filtering, and notifier/counter-specific token or key matching.
- Dependencies: heavy use of URCU lists/hash lists, probe registration APIs, sessiond registration helpers (`ustcomm_register_*`), bytecode/filter plumbing, counter transport hooks, context management, and hash helpers (`jhash`).
- Integration role: this is the bridge between static probe descriptors and runtime activation. It creates runtime event objects only when enabled, registers them to sessiond, registers/unregisters tracepoint callbacks, and updates filter/capture evaluation state.
- Risks: correctness depends on synchronization ordering: RCU grace periods before freeing registered objects, consistent unsync/sync enabler movement, and metadata invariants once channels are registered. Duplicate detection also depends on channel/token/key matching, not just event descriptor identity.
- Study notes: follow the flow `enabler create -> sync -> create event if missing -> register to sessiond -> register probe callback` to understand runtime activation. Counter support is clearly feature-gated by `CONFIG_LTTNG_UST_EXPERIMENTAL_COUNTER`.
