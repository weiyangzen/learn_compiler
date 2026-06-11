# Research: sources/lttng-tools/src/common/event-rule/event-rule.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/event-rule/event-rule.cpp`
- Purpose: abstract base implementation for event rules: type/domain dispatch, refcounting, validation, wire serialization, equality, hashing, MI output, and generation hooks.
- Important symbols: `lttng_event_rule_get_type/domain_type`, `init/get/put/destroy`, `serialize`, `create_from_payload`, `generate_filter_bytecode`, `generate_exclusions`, `generate_lttng_event`, `targets_agent_domain`, `type_str`, `hash`, `mi_serialize`.
- Dependencies/integration/risks: all concrete rule types plug function pointers into this interface; deserialization switch is the central protocol dispatch point; unsupported/unknown rule types log and fail or `abort()`, so adding a new rule requires wiring every dispatch table here.
