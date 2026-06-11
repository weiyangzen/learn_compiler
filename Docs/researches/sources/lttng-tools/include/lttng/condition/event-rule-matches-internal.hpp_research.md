# Research: sources/lttng-tools/include/lttng/condition/event-rule-matches-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/condition/event-rule-matches-internal.hpp`
Internal definition of the “event rule matches” condition and evaluation. Important symbols are `lttng_capture_descriptor` (event expression plus compiled bytecode), `lttng_condition_event_rule_matches` with optional error counter index and a dynamic array of capture descriptors, and `lttng_evaluation_event_rule_matches` which stores MessagePack capture payload plus a lazily decoded cached `lttng_event_field_value`. Integration role is advanced trigger matching/capture; main risks are bytecode generation correctness, cache/payload coherence, and ownership of dynamic arrays and decoded values.
