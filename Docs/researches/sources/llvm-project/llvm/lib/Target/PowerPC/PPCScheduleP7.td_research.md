# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP7.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP7.td`
- Purpose: POWER7 resource-based scheduling model with explicit `InstRW` mappings for many concrete opcodes/regex groups.
- Important symbols/config: `P7Model` configures issue/load/mispredict/micro-op buffers and unsupported features; resources distinguish LSU/FXU/FPU/VMX/DFU/BRU/CRU plus dispatch ports; `InstRW` entries bind named instructions and regex classes to latency/resource combinations.
- Dependencies/integration: relies on backend opcode names and generated instruction definitions; chosen through subtarget scheduling model rather than `InstrItineraryData`.
- Risks/study notes: `CompleteModel = 0`, so unmapped or newer instructions may fall back poorly; heavy regex use means renaming opcodes can silently desynchronize schedule coverage.
