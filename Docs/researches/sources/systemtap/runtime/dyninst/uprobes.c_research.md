# Research: sources/systemtap/runtime/dyninst/uprobes.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/uprobes.c`
Implements exported dyninst probe/target metadata accessors over translator-generated `stapdu_targets` and `stapdu_probes`. It is read-only ABI glue for stapdyn mutators; risk is minimal beyond strict dependence on translator-generated tables and bounds checks returning sentinel `-1`.
