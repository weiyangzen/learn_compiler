# Research: sources/lttng-tools/src/common/actions/notify.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/actions/notify.cpp`
- Implements the `notify` action subtype, whose main payload is a rate policy.
- Important symbols are `lttng_action_notify_create()`, `*_serialize()`, `*_create_from_payload()`, `set/get_rate_policy()`, and `lttng_action_notify_mi_serialize()`. Dependencies are the base action framework, rate-policy serialization/copy helpers, and MI output.
- Integration role is the simplest concrete action and a good reference for the action subtype pattern. Risk is low; the main study point is that notify relies entirely on the rate-policy object for configurable behavior.
