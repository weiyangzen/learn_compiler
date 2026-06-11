# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG3.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG3.td`
- Purpose: minimal itinerary table for the classic G3/750 pipeline.
- Important symbols/config: defines only `FuncUnit`s and `G3Itineraries`; no bypass table and no `SchedMachineModel` block in this file.
- Dependencies/integration: old-style scheduling only, via `IIC_*` to `InstrStage` mappings; relies on external selection of this itinerary set by CPU name.
- Risks/study notes: very coarse-grained model, often one stage per instruction class with no operand-cycle detail; good for basic hazard grouping but weak for modern scheduler precision.
