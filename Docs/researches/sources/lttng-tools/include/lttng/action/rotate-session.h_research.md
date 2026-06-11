# Research: sources/lttng-tools/include/lttng/action/rotate-session.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/rotate-session.h`
Public API for “rotate recording session” actions: create, set/get target session name, and set/get rate policy. The header documents that creation yields an initially invalid object until a session name is set. Risk area is caller ordering: validation depends on required fields being supplied before use.
