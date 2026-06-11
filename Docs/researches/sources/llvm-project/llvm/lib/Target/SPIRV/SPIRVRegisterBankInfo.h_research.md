# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterBankInfo.h

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterBankInfo.h`
- Purpose: declares the generated base register-bank info class and the final SPIR-V override class.
- Important symbols: `SPIRVGenRegisterBankInfo`, `SPIRVRegisterBankInfo`, and the override of `getRegBankFromRegClass`.
- Dependencies: LLVM `RegisterBankInfo` plus generated `SPIRVGenRegisterBank.inc`.
- Integration role: type declaration support for the `.cpp` mapping logic and subtarget-owned `RegisterBankInfo`.
- Risks: none here beyond generated-code coupling.
- Study notes: the design is standard LLVM target boilerplate with one target-specific override.
