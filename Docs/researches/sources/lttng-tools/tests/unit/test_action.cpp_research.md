# Research: sources/lttng-tools/tests/unit/test_action.cpp

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/test_action.cpp`
Purpose: C++ unit test for the action API family: notify, list, rotate-session, start-session, stop-session, and snapshot-session. It validates type identity, default/custom rate policies, session-name setters/getters, list iteration, and serialize/deserialize equality.
Study notes: important dependencies are internal action headers, payload/payload-view support, and TAP; the C++ range adapters `lttng::ctl::const_action_list_view` and `action_list_view` are notable integration points. Risk is mainly around serialization format evolution and default-policy assumptions (`every_n=1`).
