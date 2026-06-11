# Research: sources/lttng-modules/include/wrapper/timer.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/timer.h`
Timer API compatibility layer spanning several kernel timer API generations. It normalizes deletion, container-of access, pinned-timer setup, and `mod_timer` behavior.
Important symbols are `lttng_timer_delete_sync`, `lttng_timer_container_of`, `lttng_mod_timer_pinned`, `lttng_timer_setup`, `LTTNG_TIMER_FUNC_ARG_TYPE`, and `LTTNG_TIMER_PINNED`. Risks are API-era branching complexity and the subtle pinned-timer semantic shifts called out in the comments.
