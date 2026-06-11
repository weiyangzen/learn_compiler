# Research: sources/lttng-tools/include/lttng/rotate-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/rotate-internal.hpp`
Internal data structures behind session rotation and rotation schedules. It defines the real `lttng_rotation_handle`, concrete schedule structs for size/periodic triggers, schedule collections, and packed protocol replies for rotate, rotation-info, and list-schedules commands. Integration role spans client/sessiond ABI and in-memory schedule bookkeeping. Risks are compatibility of packed structs and the “rotation_id expires after later rotations” rule, which callers must respect.
