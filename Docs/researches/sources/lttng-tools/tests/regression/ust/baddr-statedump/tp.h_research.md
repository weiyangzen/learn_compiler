# Research: sources/lttng-tools/tests/regression/ust/baddr-statedump/tp.h

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/tp.h`
- Purpose: declares the `my_provider:my_first_tracepoint` UST tracepoint used to instantiate provider metadata in the test binary.
- Important symbols: provider macros `TRACEPOINT_PROVIDER`, `TRACEPOINT_INCLUDE`, and one `TRACEPOINT_EVENT` with integer and string fields.
- Dependencies/integration: consumed by both `prog.c` and `tp.c`, then expanded by `<lttng/tracepoint-event.h>`.
- Risks/study notes: the event is not actually emitted by `prog.c`; its presence mainly ensures realistic tracepoint-provider sections in the binary.
