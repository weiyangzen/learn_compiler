# Research: sources/lttng-tools/include/lttng/condition/buffer-usage.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/condition/buffer-usage.h`
Public API for buffer-usage trigger conditions and evaluations: create low/high conditions, set/get thresholds by ratio or bytes, bind session/channel/domain, and query evaluation usage in bytes or ratio. It defines a fairly rich property model while keeping condition/evaluation objects opaque. Study note: the docs make clear that ratio and byte thresholds override each other, which is important when reading setter sequences.
