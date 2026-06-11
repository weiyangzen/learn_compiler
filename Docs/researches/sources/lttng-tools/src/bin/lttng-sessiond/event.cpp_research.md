# Research: sources/lttng-tools/src/bin/lttng-sessiond/event.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event.cpp`
- Purpose: implements agent-domain event enable/disable flows for sessions and triggers, including filter-driven application-context activation and UST orchestrator synchronization.
- Important symbols: `event_agent_enable[_all]`, `trigger_agent_enable/disable`, `event_agent_disable[_all]`; `add_filter_app_ctx()` scans bytecode symbols for legacy app contexts and enables them; internal `agent_enable()` creates/finds `agent_event` objects and links them to an optional UST `event_rule_configuration`.
- Dependencies: agent/channel/session/UST orchestrator APIs, bytecode/filter/context utilities, URCU iteration, and public trigger/event-rule internals.
- Integration role: bridges agent logging domains (JUL/Log4j/Log4j2/Python) with UST channel/event-rule config and runtime enable/disable operations.
- Risks: several paths rely on raw ownership transfer of filter bytecode/expression pointers; disable logic mutates a const-stored config pointer via `const_cast`, reflecting a deliberate but brittle ownership split; filter application-context detection only supports legacy app-context symbols.
- Study notes: this file is a key adapter between older agent-event storage and newer orchestrator/config abstractions.
