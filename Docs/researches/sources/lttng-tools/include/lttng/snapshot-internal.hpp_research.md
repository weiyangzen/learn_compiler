# Research: sources/lttng-tools/include/lttng/snapshot-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/snapshot-internal.hpp`
Internal packed structs for snapshot outputs and snapshot output lists. `lttng_snapshot_output` stores ID, max size, name, control URL, and data URL; `lttng_snapshot_output_list` tracks iteration index, count, and backing array. This is the concrete layout behind the public opaque snapshot APIs and likely the payload exchanged with sessiond. Risks are URL buffer limits and the mutable iterator state in `output_list`.
