# Research: sources/lttng-tools/include/lttng/action/list.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/list.h`
Public API for composite trigger actions: create a list, append actions, query count, and fetch actions by index. It defines ownership rules clearly: the list owns contained actions and returned borrowed pointers. Integration role is enabling nested action trees; key risk is recursive/self-cycle prevention being a caller-visible precondition rather than enforced here.
