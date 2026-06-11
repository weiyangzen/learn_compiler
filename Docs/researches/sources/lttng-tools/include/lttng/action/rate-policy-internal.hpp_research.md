# Research: sources/lttng-tools/include/lttng/action/rate-policy-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/rate-policy-internal.hpp`
Internal contract for rate-policy serialization, equality, copy, execution checks, and MI serialization. It bridges public policy objects to payload transport and runtime execution control via `lttng_rate_policy_should_execute()`. Binary compatibility matters here because policy types are serialized/deserialized across components.
