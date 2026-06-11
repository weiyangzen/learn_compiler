# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterInfo.h

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterInfo.h`
- Purpose: declares `SPIRVRegisterInfo` and trivial frame-related overrides.
- Important symbols: `eliminateFrameIndex` always `false`, `getFrameRegister` returns `0`, plus overrides for callee-saved and reserved regs.
- Dependencies: LLVM `TargetRegisterInfo` and generated register-info declarations.
- Integration role: API surface used by `SPIRVInstrInfo`/subtarget.
- Risks: frame-related stubs emphasize that ordinary stack-frame register mechanics are mostly irrelevant here; any future frame-index use would need real implementation.
- Study notes: worth pairing with the `.td` file to understand the register classes exposed.
