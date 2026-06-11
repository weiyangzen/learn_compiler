# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG4.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG4.td`
- Purpose: itinerary model for G4/7400, extending G3 with AltiVec/vector resources.
- Important symbols/config: adds `G4_VPU`, `G4_VIU1`, `G4_VIU2`, `G4_VFPU`; covers vector classes such as `IIC_VecGeneral`, `IIC_VecFP`, `IIC_VecPerm`, `IIC_VecComplex`, plus vector loads/stores.
- Dependencies/integration: same legacy itinerary mechanism; integrates vector instruction classes into PPC scheduling without a newer machine model.
- Risks/study notes: no bypass or dispatch-port model, so vector/FP overlap is approximate; useful for understanding class-to-unit mapping more than exact throughput.
