# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-rule-configuration.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-rule-configuration.cpp`
- Purpose: tiny implementation of the event-rule configuration object.
- Important symbols: constructor stores enabled state and owning ctl event-rule pointer; `set_enabled()` mutates only the boolean.
- Dependencies: `event-rule-configuration.hpp`.
- Integration role: concrete config node owned by channel/map configurations and referenced by orchestrators/agent glue.
- Risks: enabled state is mutable while the underlying `event_rule` object is const-owned; code must treat the rule structure as immutable configuration.
- Study notes: semantics are mostly in the header and formatter.
