# Research: sources/lttng-tools/src/common/stream-info.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/stream-info.cpp`
Implements accessors and payload serialization/deserialization for stream memory-usage reporting types. C-style getter APIs return `enum lttng_data_stream_info_status`, while C++ methods on `lttng_data_stream_info_sets` serialize vectors of sets/streams into `lttng_payload`.
Important symbols are `lttng_data_stream_info_get_*`, `lttng_data_stream_info_set_get_*`, `lttng_data_stream_info_sets::serialize()`, and `create_from_payload()`. Dependencies include `binary_view`, dynamic buffers, payload types, and `nonstd::optional`-backed CPU IDs.
Integration role is sessiond/client transport for channel data-stream information, especially memory-usage reporting. Risks: deserialization trusts buffer shape and advances `offset` without visible explicit bounds checks here, so safety depends on `binary_view` behavior and upstream framing.
