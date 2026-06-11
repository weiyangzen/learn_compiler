# Research: sources/lttng-tools/src/common/actions/snapshot-session.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/actions/snapshot-session.cpp`
- Implements the `snapshot-session` action subtype with a mandatory session name, optional custom `lttng_snapshot_output`, and a rate policy.
- Core symbols are `lttng_action_snapshot_session_create()`, `set/get_session_name()`, `set/get_output()`, `set/get_rate_policy()`, and the serialization/deserialization paths that track variable-length embedded objects. Dependencies include snapshot object serialization, payload views, the base action layer, and MI writers.
- Integration role is richer than the other session actions because it embeds another structured object. Risks/study notes: deserialization is length-driven and sensitive to header correctness, and output ownership is transferred directly into the action.
