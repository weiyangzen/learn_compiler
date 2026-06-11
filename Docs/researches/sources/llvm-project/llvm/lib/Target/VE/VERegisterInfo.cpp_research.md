# Research: sources/llvm-project/llvm/lib/Target/VE/VERegisterInfo.cpp

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VERegisterInfo.cpp`
- Purpose: implements VE register policy and frame-index elimination, including custom expansion of wide pseudo loads/stores.
- Important symbols/configuration: reserves architectural registers (`SX8`-`SX17`, `VM0`, `VMP0`); calling-convention masks switch on `CallingConv::PreserveAll`; `offsetToDisp` handles odd operand layouts; nested `EliminateFrameIndex` helper expands `STQrii`/`LDQrii`, `STVM*`/`LDVM*` pseudos, and materializes large stack offsets with `LEAzii` + `ANDrm` + `LEASLrri`.
- Dependencies/integration: depends on `VESubtarget`, `VEFrameLowering`, generated register info, and VE instruction opcodes/subregister indices. This file is the concrete consumer of pseudo defs from `VEInstrVec.td`.
- Risks/study notes: several paths hardcode scratch regs (`SX13` for address materialization, `SX16` for VM spill temps) with FIXME comments instead of scavenging; pseudo expansion mutates the original `MachineInstr` in place and inserts surrounding instructions, so liveness/kill handling is subtle, especially for `VM512` super/subregister kills.
