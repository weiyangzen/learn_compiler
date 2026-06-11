# Research: sources/lttng-tools/src/common/stream-info.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/stream-info.hpp`
Defines the in-memory model for stream info: `lttng_data_stream_info`, `lttng_data_stream_info_set`, and `lttng_data_stream_info_sets`. Fields capture optional CPU id, current/max memory usage, application bitness, owner pid/uid, per-PID vs per-UID mode, and vectors of streams/sets.
Integration role is a C++ backing model for the C API and payload serialization layer. Study note: owner identity is a union keyed by `is_per_pid`, so callers must respect that discriminator.
