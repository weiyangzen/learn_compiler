# Research: sources/lttng-tools/include/lttng/action/rate-policy.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/rate-policy.h`
Public API for rate-limiting trigger actions, with opaque `lttng_rate_policy`, status/type enums, constructors for `EVERY_N` and `ONCE_AFTER_N`, accessors, and destroy. This header defines the policy vocabulary consumed by multiple action subtypes. Study note: the API is value-oriented and copy-based; callers do not manipulate internal counters directly.
