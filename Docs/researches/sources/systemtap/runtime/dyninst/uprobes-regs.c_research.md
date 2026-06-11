# Research: sources/systemtap/runtime/dyninst/uprobes-regs.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/uprobes-regs.c`
Builds `pt_regs` snapshots from varargs for dyninst uprobes, with architecture-specific partial/full register loading before calling `enter_dyninst_uprobe`. It is binary-interface glue between Dyninst instrumentation callbacks and SystemTap probe entry. Risks are architecture-specific calling convention assumptions, static `regs` storage in partial mode, and the documented i386 workaround for Dyninst argument packing bugs.
