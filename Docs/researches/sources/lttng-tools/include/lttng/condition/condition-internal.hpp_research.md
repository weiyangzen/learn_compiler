# Research: sources/lttng-tools/include/lttng/condition/condition-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/condition/condition-internal.hpp`
Internal condition base type and vtable, mirroring the action framework: `lttng_condition` has type, refcount, validate/serialize/equality/destroy/MI callbacks, plus packed `lttng_condition_comm`. Core helpers manage refcounts, validation, generic payload creation/serialization, equality, and MI formatting. Integration role is foundational for every trigger condition subtype; risks are the usual callback/reference/payload versioning issues.
