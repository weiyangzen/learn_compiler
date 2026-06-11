# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-ust-statedump-provider.h

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-ust-statedump-provider.h`
- Purpose: declares the `lttng_ust_statedump` tracepoint provider used to emit session-owned statedump events.
- Important symbols: tracepoints `start`, `bin_info`, `build_id`, `debug_link`, `procname`, and `end`.
- Event schema details: `bin_info` records base address, path, memory size, PIC/build-id/debug-link flags; `build_id` emits a byte sequence; `procname` emits a fixed-size text array of `LTTNG_UST_ABI_PROCNAME_LEN`.
- Dependencies: relies on the tracepoint code-generation macros from `lttng/tracepoint.h` and `tracepoint-event.h`, plus visible UST event/session types.
- Integration role: included by `lttng-ust-statedump.c` with probe-definition macros enabled to generate the provider’s event code.
- Risks: schema stability matters because these fields are part of emitted trace metadata; any change affects consumers.
- Study notes: this file is declarative; behavior comes from `lttng-ust-statedump.c`, which decides when and for which sessions these events are emitted.
