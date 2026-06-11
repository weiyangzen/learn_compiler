# Research: sources/lttng-tools/include/lttng/condition/evaluation-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/condition/evaluation-internal.hpp`
Internal base representation for condition evaluations, carrying the originating `lttng_condition_type` plus subtype serialize/destroy callbacks and a packed wire header. Generic helpers initialize, deserialize based on a condition, and serialize evaluations. Binary relevance is high because evaluations travel over payloads and are type-tagged by condition kind.
