# Research: sources/lttng-tools/tests/regression/ust/baddr-statedump/prog.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/prog.c`
- Purpose: minimal UST-linked executable used as a statedump target.
- Important symbols: defines `TRACEPOINT_DEFINE` and includes `tp.h`, but `main()` only sleeps and exits.
- Dependencies/integration: built together with `tp.c`/`tp.h`; the existence of the provider and the binary’s debug/build-id sections matter more than emitted user events.
- Risks/study notes: no tracepoints are emitted; the test is about process/binary statedump metadata generated when the app is traced.
