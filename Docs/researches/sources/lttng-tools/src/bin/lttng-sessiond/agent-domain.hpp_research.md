# Research: sources/lttng-tools/src/bin/lttng-sessiond/agent-domain.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/agent-domain.hpp`
- Purpose: models session configuration for agent-style domains (JUL, Log4j, Log4j2, Python), which store event-rule configs directly rather than through channels.
- Important symbols: `agent_domain` holds immutable `domain_class_`, `_event_rules` map keyed by referenced `lttng_event_rule`, templated `add_event_rule_configuration()`, throwing/non-throwing lookup helpers, and iterable dereferenced mapped-value views.
- Dependencies: `event-rule-configuration.hpp`, common container/exception helpers, `lttng/event-rule/event-rule-internal.hpp`, STL memory/hash facilities.
- Integration role: separates agent-domain configuration shape from normal UST/kernel channel-based configuration, matching the comment that agent domains have no channels.
- Risks and study notes: `_event_rules` stores keys as references into owned `event_rule_configuration` objects, so insertion ordering/lifetime is central. Move construction is supported, copy and move assignment are disabled, which avoids accidental reference invalidation through reassignment.
