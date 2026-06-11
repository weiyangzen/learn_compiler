# Research: sources/lttng-tools/include/lttng/location-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/location-internal.hpp`
Internal implementation/serialization contract for trace archive locations. `lttng_trace_archive_location` carries a refcounted tagged union for local or relay destinations, while `lttng_trace_archive_location_comm` is the packed wire format with inline payload lengths; helper functions create, serialize, deserialize, and refcount these objects. Dependencies on URCU refs, buffer views, and dynamic buffers show this object crosses daemon/client boundaries. Risks are length/payload mismatches and lifetime bugs if `get/put` discipline is violated.
