# Research: sources/lttng-tools/src/common/actions/rotate-session.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/actions/rotate-session.cpp`
- Implements the `rotate-session` action subtype: it stores a target session name and a rate policy.
- Key symbols are `lttng_action_rotate_session_create()`, `set/get_session_name()`, `set/get_rate_policy()`, `*_serialize()`, and `*_create_from_payload()`. Dependencies are the base action framework, rate-policy helpers, and MI output.
- Integration role is a trigger action that requests trace rotation on a named session. Study note: validation requires a non-empty session name, and default construction installs an `every_n(1)` policy.
