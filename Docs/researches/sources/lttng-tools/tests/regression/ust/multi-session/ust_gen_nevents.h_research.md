# Research: sources/lttng-tools/tests/regression/ust/multi-session/ust_gen_nevents.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/multi-session/ust_gen_nevents.h`
Purpose: defines four simple UST events (`tptest0`..`tptest3`) under provider `ust_gen_nevents` for multi-session testing. All four share the same `int`/`long` payload layout.
Study notes: important symbols are the four `TRACEPOINT_EVENT`s and the provider/include guards. Integration role is as a small test provider that yields predictable metadata and payloads; risk is minimal, mostly around maintaining the `TRACEPOINT_INCLUDE` placement outside the guard.
