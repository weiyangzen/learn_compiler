# Research: sources/lttng-ust/include/lttng/tp/lttng-ust-tracef.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/tp/lttng-ust-tracef.h`
Purpose: declares the internal `lttng_ust_tracef:event` tracepoint schema. Key symbols are `LTTNG_UST_TRACEPOINT_EVENT(...)` with args `(msg, len, ip)`, a UTF-8 text sequence field for `msg`, and `LTTNG_UST_TRACEPOINT_LOGLEVEL(...DEBUG)`. Dependencies are `lttng/tracepoint.h` and the tracepoint codegen machinery; risk is that payload shape must stay consistent with `tracef.h` wrappers.
