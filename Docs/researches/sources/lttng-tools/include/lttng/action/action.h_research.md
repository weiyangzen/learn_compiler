# Research: sources/lttng-tools/include/lttng/action/action.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/action.h`
Public opaque action API exposing `enum lttng_action_type`, `enum lttng_action_status`, `lttng_action_get_type()`, and `lttng_action_destroy()`. This is the stable top-level handle for trigger actions used by higher-level action-specific headers. Study note: the public surface is intentionally small; subtype behavior lives elsewhere.
