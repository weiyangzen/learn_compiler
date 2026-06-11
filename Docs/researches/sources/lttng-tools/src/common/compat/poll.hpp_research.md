# Research: sources/lttng-tools/src/common/compat/poll.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/poll.hpp`
- Purpose: public compatibility façade over `epoll` or `poll`, with shared macros and data-access conventions.
- Important symbols: `lttng_poll_event` typedef alias, `LPOLL*` event constants, `lttng_poll_create/add/del/mod/wait`, accessor macros `LTTNG_POLL_GETFD/GETEV/GETNB`, init/reset/clean helpers.
- Dependencies/integration: included by event-loop code that wants one API independent of backend.
- Risks/study notes: macro-heavy design hides backend differences; `LTTNG_CLOEXEC` is emulated differently depending on epoll availability; callers should respect that `GETNB`/event arrays mean slightly different internal things per backend.
