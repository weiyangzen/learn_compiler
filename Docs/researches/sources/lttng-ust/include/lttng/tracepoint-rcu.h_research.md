# Research: sources/lttng-ust/include/lttng/tracepoint-rcu.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/tracepoint-rcu.h`
Purpose: abstracts RCU operations used by tracepoint fast paths. Under `_LGPL_SOURCE` it aliases directly to `lttng_ust_urcu_*`; otherwise it routes through function pointers in `lttng_ust_tracepoint_dlopen_ptr` and exposes `LTTNG_UST_TP_RCU_LINK_TEST()`. Integration role is allowing callsites to work with either direct or dynamically resolved URCU support; risk is null/partially initialized dynamic symbols in non-LGPL mode.
