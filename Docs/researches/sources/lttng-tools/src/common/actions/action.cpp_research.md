# Research: sources/lttng-tools/src/common/actions/action.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/actions/action.cpp`
- Implements the base `lttng_action` object model: type tagging, refcounting, validation, serialization, deserialization dispatch, equality, execution counters, error-query result aggregation, and MI serialization.
- Central symbols are `lttng_action_init()`, `lttng_action_get/put/destroy()`, `lttng_action_serialize()`, `lttng_action_create_from_payload()`, `lttng_action_should_execute()`, and `lttng_action_mi_serialize()`. Dependencies include URCU refcounting, dynamic payload buffers, action subtype create functions, error-query objects, and MI writers.
- Integration role is the common ABI/runtime backbone for trigger actions. Risks/study notes: subtype dispatch is enum-driven and must stay synchronized with serialized formats, and MI serialization has special recursion handling for action lists.
