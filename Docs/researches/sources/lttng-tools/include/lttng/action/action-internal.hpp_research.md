# Research: sources/lttng-tools/include/lttng/action/action-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/action-internal.hpp`
Internal action base type and vtable: `struct lttng_action` carries `urcu_ref`, type, callbacks for validate/serialize/equality/destroy/rate-policy/error-query/MI serialization, plus execution counters. It also defines packed wire header `lttng_action_comm` and internal helpers like `lttng_action_create_from_payload()` and execution counter updates. Integration role is the common runtime/serialization contract for all trigger actions; risks are callback discipline, reference-count correctness, and packed protocol compatibility.
