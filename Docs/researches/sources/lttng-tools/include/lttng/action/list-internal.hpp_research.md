# Research: sources/lttng-tools/include/lttng/action/list-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/list-internal.hpp`
Internal helpers for action-list deserialization and MI serialization, plus C++ random-access wrapper adapters in `lttng::ctl`. Important symbols are `lttng_action_list_create_from_payload()`, mutable borrow by index, and the `action_list_view`/`const_action_list_view` types backed by `random_access_container_wrapper`. Risks are exception boundaries in the C++ wrapper and dependency on `lttng_action_list_get_count()` staying consistent with underlying storage.
