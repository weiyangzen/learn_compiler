# Research: sources/lttng-tools/src/bin/lttng-sessiond/event.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event.hpp`
- Purpose: declares agent-event control functions used by session and trigger code.
- Important symbols: enable/disable APIs for sessions and triggers plus `event_get_default_agent_ust_name()`.
- Dependencies: `event-rule-configuration.hpp`, `lttng_event`, forward-declared `agent` and UST `domain_orchestrator`.
- Integration role: thin public surface over `event.cpp`’s agent/orchestrator bridge.
- Risks: caller ownership expectations for `filter` and `filter_expression` are not encoded in types and must be learned from implementation.
- Study notes: read only as a function index; important semantics are in `event.cpp`.
