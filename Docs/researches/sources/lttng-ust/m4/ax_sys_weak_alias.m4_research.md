# Research: sources/lttng-ust/m4/ax_sys_weak_alias.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_sys_weak_alias.m4`
Purpose: detect how the toolchain expresses weak aliases and whether aliases work across object files. It tests attribute-based aliases, `#pragma weak`, HP secondary definitions, and Cray duplicate pragmas, then defines `HAVE_SYS_WEAK_ALIAS*` macros and substitutes `WEAK_ALIAS`/`WEAK_ALIAS_CROSSFILE`. Integration role is ABI/toolchain-sensitive support for optional symbol indirection. Risk: cross-file behavior is probed by synthesizing multiple test files and rewriting `ac_link`, so failures here are subtle but important for symbol-resolution correctness.
