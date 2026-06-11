# Research: sources/lttng-modules/include/wrapper/irqdesc.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/irqdesc.h`
Declaration wrapper for `irq_to_desc()` access, plus a canary function to force compile-time visibility checks. The actual wrapper implementation is elsewhere.
Purpose is compatibility and optional kallsyms-based indirection, though only the prototype is visible here. Study note: the canary pattern appears in several wrapper headers.
