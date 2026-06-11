# Research: sources/perfetto/ui/src/components/cpu.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/cpu.ts`
Tiny value object representing a CPU plus machine context. `Cpu.toString()` uses `maybeMachineLabel()` from public utils to append machine labeling. Integration is simple display logic; risk is negligible.
