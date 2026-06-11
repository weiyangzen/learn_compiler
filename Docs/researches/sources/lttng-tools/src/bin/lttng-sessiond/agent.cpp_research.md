# Research: sources/lttng-tools/src/bin/lttng-sessiond/agent.cpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/agent.cpp`
- Purpose: implements agent-domain state, agent-app socket protocol, enable/disable/list operations, and per-domain trigger agent tables.
- Important symbols: hash matchers `ht_match_event_by_name()`/`ht_match_event()` define uniqueness by name + loglevel + filter; socket helpers `send_header()`, `send_payload()`, `recv_reply()` implement big-endian agent protocol; `enable_event()`, `disable_event()`, `app_context_op()`, `list_events()` marshal concrete agent commands; `agent_update()` replays enabled events/contexts to a newly registered app; `agent_find_event_by_trigger()` maps trigger event rules to agent event lookup keys.
- Dependencies: sessiond comm agent protocol structs, URCU hash/list utilities, LTTng event-rule/condition/log-level internals, UST app constants, and various global hash tables.
- Integration role: this is the core sessiond-side representation and transport logic for agent-backed logging instrumentation, used both by sessions and by trigger/event-notifier paths.
- Risks: protocol I/O assumes whole-message sends/receives and maps short reads to generic failures; `enabled_count` is a refcount, so mismatched enable/disable calls can leave remote agents incorrectly programmed; cleanup uses RCU-delayed reclamation, so publication/unpublication order matters.
- Study notes: two different scopes exist: session-scoped `agent` objects and global per-event-notifier-domain agents. Also note the non-owning `ust_event_rule_config` pointer in `agent_event`; visible code documents its purpose but not its assignment site.
