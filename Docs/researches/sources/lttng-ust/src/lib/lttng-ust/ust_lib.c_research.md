# Research: sources/lttng-ust/src/lib/lttng-ust/ust_lib.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/ust_lib.c`
Purpose: probe-definition translation unit for the `lttng_ust_lib` provider. Important symbols/config: `LTTNG_UST_TRACEPOINT_PROVIDER_HIDDEN_DEFINITION`, `LTTNG_UST_TRACEPOINT_CREATE_PROBES`, `LTTNG_UST_TP_IP_PARAM ip`; deps: `ust_lib.h`. Integration role: single TU that instantiates tracepoint probes declared in the provider header; risk/study note: almost all behavior comes from macro side effects, so the include order and defines are the real implementation.
