# Research: sources/lttng-tools/include/lttng/snapshot.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/snapshot.h`
Public API for snapshot outputs and snapshot operations. It provides create/destroy, simple getters/setters, helpers for local/network destination forms, add/delete/list iteration, and `lttng_snapshot_record()`. Integration role is snapshot-mode session output management, distinct from regular/live session output descriptors. Study note: the API is older and fairly procedural; comments clarify that `wait` is currently ignored because recording is always synchronous.
