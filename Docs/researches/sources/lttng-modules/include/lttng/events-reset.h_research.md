# Research: sources/lttng-modules/include/lttng/events-reset.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/events-reset.h`
- Resets the LTTng tracepoint DSL by undefining and redefining declaration, field, and encoding macros to empty expansions.
- It wipes both structural tracepoint macros (`LTTNG_TRACEPOINT_EVENT_*`, `TP_PROTO`, `TP_FIELDS`, etc.) and the large family of `ctf_*`, `ctf_user_*`, and `_ctf_*` helpers.
- Integration role is hygiene between different macro-expansion passes over trace headers: declaration pass, sizing pass, write pass, no-write pass, and code generation all need clean macro state.
- Risks/study notes: include order is critical. If this reset layer is skipped or partially applied, stale macro definitions can corrupt later tracepoint expansions in hard-to-debug ways.
