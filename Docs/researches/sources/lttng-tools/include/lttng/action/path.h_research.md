# Research: sources/lttng-tools/include/lttng/action/path.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/path.h`
Public opaque API for action paths with create/get-count/get-index/destroy functions and `lttng_action_path_status`. Its documentation explains the path semantics relative to nested action lists very explicitly. Integration role is addressing specific actions inside composite triggers; risk is index validity only being checked when paths are resolved elsewhere.
