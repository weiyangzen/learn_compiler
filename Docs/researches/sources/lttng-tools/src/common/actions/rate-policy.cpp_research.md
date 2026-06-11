# Research: sources/lttng-tools/src/common/actions/rate-policy.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/actions/rate-policy.cpp`
- Implements rate-policy objects shared by actions, currently `EVERY_N` and `ONCE_AFTER_N`, including creation, copy, serialization, equality, execution decision logic, and MI output.
- Important symbols are `lttng_rate_policy_*_create()`, `lttng_rate_policy_create_from_payload()`, `lttng_rate_policy_should_execute()`, and the subtype-specific serializers/equality functions. Dependencies are dynamic payload/buffer helpers and MI writers.
- Integration role is behavioral gating for action execution in triggers. Study points: serialized form is subtype-tagged, `interval/threshold == 0` is rejected up front, and execution semantics use the caller-maintained request counter exactly as-is.
