# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMCInstLower.h

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMCInstLower.h`
- Purpose: declares the MI-to-MC lowering helper.
- Important symbols: `class SPIRVMCInstLower` with single `lower(...)` entrypoint.
- Dependencies/integration: forward-declares `MCInst`, `MachineInstr`, and `SPIRV::ModuleAnalysisInfo`; implementation lives entirely in the `.cpp`.
- Study note: tiny API surface reflects that most state is carried through `ModuleAnalysisInfo`, not the lowerer object.
