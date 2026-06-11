# Research: sources/lttng-tools/include/lttng/action/notify.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/notify.h`
Public API for the “notify” action: create it, set/get its rate policy, and rely on `lttng_action_destroy()` for cleanup. The header makes “every time” the default rate policy. Study note: this is one of the simplest action subtypes and a good reference for the action/policy pattern.
