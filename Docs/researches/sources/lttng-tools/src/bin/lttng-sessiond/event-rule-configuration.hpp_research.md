# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-rule-configuration.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-rule-configuration.hpp`
- Purpose: declares immutable-owned event-rule config objects and rich formatting support for many event-rule flavors.
- Important symbols: `event_rule_configuration` with `is_enabled` plus `lttng::ctl::event_rule_uptr`; formatter helpers decode log-level rules, kernel/user-space probe locations, exclusions, and per-domain rule details.
- Dependencies: many public `lttng/event-rule/*` headers, ctl formatting/memory helpers, optional/string support.
- Integration role: this is the session configuration wrapper around ctl-layer event-rule objects, with logging tailored for diagnostics and debug output.
- Risks: formatter coverage is manual and partial; new event-rule types need explicit support to avoid low-information logs.
- Study notes: the formatter helper section is effectively a catalog of which rule attributes sessiond currently considers important for diagnostics.
