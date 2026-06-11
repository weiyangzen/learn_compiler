# Research: sources/lttng-tools/tests/unit/test_condition.cpp

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/test_condition.cpp`
Purpose: unit test for `lttng_condition_event_rule_matches` around a user-tracepoint event rule with pattern, filter, exclusions, and a log-level rule. It validates that the condition references the original rule and survives serialization/deserialization.
Study notes: critical symbols are `lttng_event_rule_user_tracepoint_*`, `lttng_log_level_rule_at_least_as_severe_as_create()`, and `lttng_condition_serialize()`. Risk is that equality semantics must remain stable across internal rule serialization changes.
