# Research: sources/lttng-tools/src/common/actions/list.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/actions/list.cpp`
- Implements `LTTNG_ACTION_TYPE_LIST`, a composite action containing an ordered sequence of child actions.
- Key symbols are the internal `lttng_action_list` struct, `lttng_action_list_create_from_payload()`, `lttng_action_list_mi_serialize()`, `lttng_action_list_add_action()`, and accessors like `get_count()` / `get_at_index()`. Dependencies include dynamic pointer arrays, payload views, base action serialization, and MI writers.
- Integration role is to support trigger actions that fan out into multiple non-list actions. Study notes: nested lists are deliberately rejected to avoid cycles/complexity, and MI serialization reuses a mutable action-path stack for error-query addressing.
