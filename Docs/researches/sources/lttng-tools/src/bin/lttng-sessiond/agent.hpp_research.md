# Research: sources/lttng-tools/src/bin/lttng-sessiond/agent.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/agent.hpp`
- Purpose: declares the agent subsystem’s data structures and API surface.
- Important symbols: protocol version macros `AGENT_MAJOR_VERSION`/`AGENT_MINOR_VERSION`; global hash tables `the_agent_apps_ht_by_sock` and `the_trigger_agents_ht_by_domain`; `agent_event` with `enabled_count`, filter/exclusion payloads, and optional backing `ust_event_rule_config`; `agent` container with per-domain event hash and app context list.
- Dependencies: LTTng public types, common hash tables, URCU lists.
- Integration role: acts as the contract between sessiond orchestration/control code and the agent subsystem.
- Risks and study notes: comments clarify that `enabled_count` is not boolean and that `agent_event` access is protected by the session list lock. The API includes `agent_delete_event()` declaration, but its implementation is not shown in the provided subset.
