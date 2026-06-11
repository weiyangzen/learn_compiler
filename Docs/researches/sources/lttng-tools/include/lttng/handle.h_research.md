# Research: sources/lttng-tools/include/lttng/handle.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/handle.h`
Purpose: public session handle type pairing a session name with a domain summary. Important symbols: `struct lttng_handle`, `lttng_create_handle()`, `lttng_destroy_handle()`. Dependencies: domain API and export macros. Integration role: common context object passed to many session/channel/event APIs. Risks/study notes: comments note that some functions ignore one half of the pair, so callers must still construct handles carefully for each API’s specific expectations.
