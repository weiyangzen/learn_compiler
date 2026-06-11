# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP8.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP8.td`
- Purpose: POWER8 resource model with detailed port sharing across fixed-point, load/store, VSX/VMX, crypto, and decimal FP.
- Important symbols/config: `P8Model` adds issue/micro-op buffer sizes and unsupported features; resources separate execution units from dispatch ports (`P8_PORT_*` and `P8_ISSUE_*`), then map opcode sets via `InstRW`.
- Dependencies/integration: depends on concrete PPC opcode names and regex groupings; includes AIX/ELF-relevant loads/stores, crypto ops, DFP, VSX direct moves, and vector permute/ALU classes.
- Risks/study notes: `CompleteModel = 0` and comments acknowledge workarounds/limitations, especially around non-P8 instruction listing and cracked-instruction dispatch; port/resource overlap is nuanced, so study both issue and execution resources together.
