# Research: sources/lttng-tools/src/common/channel.cpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/channel.cpp`
- Purpose: channel object lifecycle, serialization/deserialization, default extended-attribute initialization, and flattening arrays of heap-backed channels into contiguous storage.
- Important symbols: `lttng_channel_copy`, `lttng_channel_create_internal`, `lttng_channel_create_from_buffer`, `lttng_channel_serialize`, `lttng_channel_set_default_extended_attr`, `lttng_channels_create_and_flatten_from_buffer`.
- Dependencies/integration: uses `lttng_buffer_view`, dynamic buffer/pointer array utilities, session daemon comm structs, optional-value macros, and public/internal channel structs.
- Risks/study notes: deserialization validates name containment with `lttng_buffer_view_contains_string`; flattening rewrites `attr.extended.ptr` to point inside a contiguous returned block, so later reallocation would be invalid; parsing cannot infer domain from payload, hence internal constructor path.
