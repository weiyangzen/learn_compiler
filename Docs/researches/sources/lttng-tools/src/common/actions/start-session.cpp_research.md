# Research: sources/lttng-tools/src/common/actions/start-session.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/actions/start-session.cpp`
- Implements the `start-session` action subtype, storing a session name plus rate policy.
- Important symbols are `lttng_action_start_session_create()`, `set/get_session_name()`, `set/get_rate_policy()`, and the subtype’s serialize/deserialize/MI functions. Dependencies are the base action framework and rate-policy helpers.
- Integration role is the trigger-action counterpart of the CLI `start` command. Study note: construction again defaults to `every_n(1)`, making rate limiting opt-in rather than required.
