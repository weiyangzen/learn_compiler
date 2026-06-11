# Research: sources/lttng-tools/include/lttng/session-descriptor-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/session-descriptor-internal.hpp`
Internal representation and serialization helpers for session descriptors. It defines session descriptor type/output-type enums used in the control protocol and declares helpers to serialize/deserialize, query output/trace-format properties, fill local/network URIs, set default output paths, and clone descriptors. Dependencies on `uri.hpp`, buffers, and `lttng_error_code` show it is the bridge between public descriptor builders and daemon commands. Risk is semantic complexity: regular/snapshot/live and none/local/network output axes are separate and must stay consistent.
