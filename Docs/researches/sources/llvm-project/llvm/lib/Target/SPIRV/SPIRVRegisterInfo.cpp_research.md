# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterInfo.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterInfo.cpp`
- Purpose: implements the target register info for SPIR-V’s pseudo-register model.
- Important symbols: constructor initializes base with `SPIRV::ID0`; `getReservedRegs` reserves nothing; `getCalleeSavedRegs` returns only the zero terminator entry.
- Dependencies: generated register info and `MachineFunction`.
- Integration role: reflects that SPIR-V is not a physical-register architecture in the usual backend sense.
- Risks: the “reserve nothing / no callee-saved regs” model is only valid because later lowering targets IDs, not hardware allocation.
- Study notes: extremely small implementation; most behavior is effectively “not applicable” for SPIR-V.
