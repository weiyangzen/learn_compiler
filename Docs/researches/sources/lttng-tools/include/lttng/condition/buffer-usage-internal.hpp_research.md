# Research: sources/lttng-tools/include/lttng/condition/buffer-usage-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/condition/buffer-usage-internal.hpp`
Internal state and wire structs for “buffer usage high/low” conditions and their evaluations. `lttng_condition_buffer_usage` stores mutually exclusive byte/ratio thresholds, session/channel names, and optional domain, while packed comm structs serialize them; evaluation structs carry `buffer_use` and `buffer_capacity`. Risks are threshold-mode exclusivity, payload compatibility, and domain/name completeness being necessary for validation elsewhere.
