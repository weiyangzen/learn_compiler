# Research: sources/lttng-tools/tests/unit/test_rate_policy.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_rate_policy.cpp`
- Purpose: covers the rate policy API for `EVERY_N` and `ONCE_AFTER_N`.
- Important symbols: `lttng_rate_policy_every_n_create/get_interval`, `...once_after_n_create/get_threshold`, `lttng_rate_policy_is_equal`, `lttng_rate_policy_serialize/create_from_payload`, `NUM_TESTS 42`.
- Dependencies: rate-policy internal/public headers and payload helpers.
- Integration role: regression net for action throttling configuration objects that are likely embedded in trigger/action definitions.
- Risks/study notes: explicitly documents current `is_equal(nullptr, nullptr) == false` behavior as legacy/questionable. Tests are mostly constructor/getter/equality round-trips.
