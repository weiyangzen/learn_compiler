# Research: sources/lttng-ust/include/lttng/ust-tracepoint-event-reset.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-tracepoint-event-reset.h`
Purpose: resets the entire tracepoint-event macro namespace between codegen passes. It undefines and neutralizes event-class/instance macros, field helpers, write helpers, nowrite helpers, enum helpers, and related public aliases. Integration role is macro hygiene for the staged re-inclusion model; risk is that any missed macro would contaminate later phases.
