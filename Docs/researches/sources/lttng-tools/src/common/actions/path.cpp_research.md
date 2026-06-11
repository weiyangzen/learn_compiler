# Research: sources/lttng-tools/src/common/actions/path.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/actions/path.cpp`
- Implements `lttng_action_path`, a small serializable object representing indexes into nested action lists for error-query addressing.
- Key symbols are `lttng_action_path_create()`, `get_index_count()`, `get_index_at_index()`, `copy()`, `create_from_payload()`, and `serialize()`. Dependencies are the dynamic array and payload helpers.
- Integration role is internal plumbing for error reporting and MI serialization of nested actions. Study note: a zero-length path is meaningful and represents a trigger with a single non-list action.
