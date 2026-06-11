# Research: sources/lttng-tools/src/common/conditions/event-rule-matches.cpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/conditions/event-rule-matches.cpp`
- Purpose: most complex condition subtype here; represents “event rule matches” triggers, serializes capture descriptors/event expressions, deserializes them, generates capture bytecode, and decodes MessagePack capture payloads into typed event field values.
- Important symbols: `serialize_event_expr`, `event_expr_from_payload`, `lttng_condition_event_rule_matches_*`, `lttng_evaluation_event_rule_matches_*`, capture descriptor storage/destructor, many MessagePack decoding helpers (`event_field_value_from_obj`, enum/blob decoders).
- Dependencies/integration: ties together event rules, event expressions, bytecode generation, dynamic pointer arrays, `msgpack`, and event-field-value APIs; this is the bridge from runtime capture payload bytes to higher-level typed values.
- Risks/study notes: supported capture descriptors are restricted by event-rule type; MessagePack map schema for enums/BLOBs is hard-coded and binary-format sensitive; decoding assumes root array ordering matches capture descriptor order; several error paths are defensive and worth keeping aligned with producer-side encoding.
