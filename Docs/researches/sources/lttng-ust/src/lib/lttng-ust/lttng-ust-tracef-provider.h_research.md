# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-ust-tracef-provider.h

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-ust-tracef-provider.h`
- Purpose: provider wrapper for the `lttng_ust_tracef` tracepoint definitions.
- Important symbols/configuration: sets `LTTNG_UST_TRACEPOINT_PROVIDER` to `lttng_ust_tracef`, includes `lttng/tp/lttng-ust-tracef.h`, defines `LTTNG_UST_TP_IP_PARAM ip`, and points `LTTNG_UST_TRACEPOINT_INCLUDE` at `./tp/lttng-ust-tracef.h` before including `tracepoint-event.h`.
- Dependencies: tracepoint code-generation headers and the provider-specific `tp` header.
- Integration role: standard UST provider boilerplate used to generate event metadata/probe code for `tracef` instrumentation.
- Risks: mostly build-time/schema risks; provider macro mismatches or incorrect include paths would break generated tracepoint definitions.
- Study notes: compare with the tracelog provider header; they follow the same generation pattern with different included schema headers.
