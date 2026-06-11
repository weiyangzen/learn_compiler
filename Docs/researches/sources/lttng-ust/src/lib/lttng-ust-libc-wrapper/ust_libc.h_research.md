# Research: sources/lttng-ust/src/lib/lttng-ust-libc-wrapper/ust_libc.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-libc-wrapper/ust_libc.h`
Tracepoint-provider definition for the libc wrapper. It fixes the event schemas and preserves caller IP as an unused field controlled by `LTTNG_UST_TP_IP_PARAM`; study note: pointer fields are emitted in hex form, which matters for downstream analysis tooling.
