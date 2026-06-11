# Research: sources/lttng-tools/include/lttng/action/start-session.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/start-session.h`
Public API for “start recording session” actions with create, set/get session name, and set/get rate policy. The pattern matches rotate/stop: initial invalid object, then caller populates required fields. Study note: this family of headers is intentionally regular, which helps compare subtype semantics quickly.
