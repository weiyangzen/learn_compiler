# Research: sources/lttng-tools/tests/regression/tools/filtering/tp.c

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/filtering/tp.c`
- Purpose: instantiates the tracepoint provider probes declared in `tp.h`.
- Important symbol: `TRACEPOINT_CREATE_PROBES` before including `tp.h`.
- Dependencies: the LTTng tracepoint code-generation model.
- Integration role: build companion TU required so `gen-ust-events.c` can link concrete probe definitions.
- Risks: essentially none beyond provider/header mismatch.
- Study note: this is standard LTTng-UST provider boilerplate.
