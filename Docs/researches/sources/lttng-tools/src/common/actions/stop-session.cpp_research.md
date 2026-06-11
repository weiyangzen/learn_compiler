# Research: sources/lttng-tools/src/common/actions/stop-session.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/actions/stop-session.cpp`
- Implements the `stop-session` action subtype with the same structural pattern as `start-session`.
- Key symbols are `lttng_action_stop_session_create()`, `set/get_session_name()`, `set/get_rate_policy()`, and the subtype-specific serialization/deserialization paths. Dependencies are the base action and rate-policy layers plus MI support.
- Integration role is the trigger-action counterpart of session stopping. One notable risk is visible in MI serialization: it opens `mi_lttng_element_action_start_session` instead of a stop-specific element, which looks like a likely reporting bug.
