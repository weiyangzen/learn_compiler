# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/machines.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/machines.ts`
- Purpose: lists machine table rows in a per-machine key/value presentation.
- Important symbols: `loadMachinesData`, `MachinesTab`, `MachineListSection`, `machineRowSpec`.
- Dependencies: `machine` table, grid widgets, `NUM_NULL/STR_NULL`.
- Integration role: optional tab shown for multi-machine sessions; overview also uses `machineCount`.
- Study note: renders only non-null fields, iterating keys from `machineRowSpec` to keep display order consistent with spec declaration.
