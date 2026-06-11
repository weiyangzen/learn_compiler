# Research: sources/lttng-ust/include/lttng/tp/lttng-ust-tracelog.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/tp/lttng-ust-tracelog.h`
Purpose: declares a shared event class for tracelog-style events, then instantiates one event per loglevel. Important symbols are `LTTNG_UST_TRACEPOINT_EVENT_CLASS(lttng_ust_tracelog, tlclass, ...)`, the `LTTNG_UST_TP_TRACELOG_TEMPLATE` macro, and instances for all severity/debug levels. Integration role is avoiding duplicated schema definitions across levels; risk is macro expansion volume and strict coupling between class args and instance args.
