# Research: sources/lttng-ust/src/lib/lttng-ust/tracef.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/tracef.c`
Purpose: implements `tracef`-style varargs and `va_list` wrappers around a hidden tracepoint provider. Important symbols: `lttng_ust__tracef`, `lttng_ust__vtracef`, `LTTNG_UST_TRACELOG_VARARG`, `LTTNG_UST_TRACELOG_VALIST`, provider callback `lttng_ust_tracepoint_cb_lttng_ust_tracef___event`; deps: `common/tracer.h`, `tracelog-internal.h`, generated provider header. Integration role: convenience API turning printf-style messages into tracepoint events with caller IP capture; risk/study note: formatting work happens before callback emission, so malloc/vsnprintf paths matter for hot-path cost and reentrancy analysis.
