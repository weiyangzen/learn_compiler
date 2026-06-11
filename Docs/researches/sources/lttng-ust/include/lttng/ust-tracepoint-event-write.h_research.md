# Research: sources/lttng-ust/include/lttng/ust-tracepoint-event-write.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-tracepoint-event-write.h`
Purpose: macro mapping layer for normal writable fields in tracepoint provider definitions. Each macro forwards to an internal generator macro with `nowrite = 0`, while also fixing default byte order, encoding, and integer base. Integration role mirrors `...-nowrite.h` in the multi-pass generator; risk is include-order sensitivity and token-paste fragility.
