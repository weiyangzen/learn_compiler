# Research: sources/lttng-tools/tests/unit/test_log_level_rule.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_log_level_rule.cpp`
- Purpose: validates the standalone log-level rule API for `EXACTLY` and `AT_LEAST_AS_SEVERE_AS`.
- Important symbols: `lttng_log_level_rule_*_create/get_level/get_type`, `lttng_log_level_rule_serialize()`, `..._create_from_payload()`, `..._is_equal()`, `NUM_TESTS 29`.
- Dependencies: log-level-rule internal/public headers plus payload helpers.
- Integration role: provides base coverage for objects later embedded in event rules for logging domains.
- Risks/study notes: invalid-input testing is present, but only around null/type misuse. There is no fuzzing of serialized payloads or cross-version compatibility coverage here.
