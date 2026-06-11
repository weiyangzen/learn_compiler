# Research: sources/lttng-tools/src/common/log-level-rule.cpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/log-level-rule.cpp`
- Purpose: models log-level filter rules for tracing event rules, with two variants: exact match and “at least as severe as”.
- Important symbols: constructors/getters `lttng_log_level_rule_exactly_*` and `*_at_least_as_severe_as_*`, codec `lttng_log_level_rule_create_from_payload` / `_serialize`, utility operations `is_equal`, `copy`, `hash`, `to_loglevel`, and MI serializer `lttng_log_level_rule_mi_serialize`.
- Dependencies/integration: uses internal comm layout from `lttng/log-level-rule-internal.hpp`, dynamic payload buffers, hashtable hashing, and MI element names from `mi-lttng.hpp`; integrates into event-rule serialization and MI reporting.
- Risks/study notes: unknown deserialized rule types `abort()` instead of yielding invalid status; serialized form is a tiny fixed struct, so ABI drift in `type` or `level` fields is important; null rule serializes as no-op (`ret = 0`), which callers must interpret correctly.
