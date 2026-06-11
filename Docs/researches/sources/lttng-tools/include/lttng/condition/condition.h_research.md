# Research: sources/lttng-tools/include/lttng/condition/condition.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/condition/condition.h`
Public opaque base API for trigger conditions with type/status enums, `lttng_condition_get_type()`, and destroy. The enum space includes session-consumed-size, buffer-usage high/low, session-rotation ongoing/completed, and event-rule matches. It is the top-level public entry point for all condition subtypes.
