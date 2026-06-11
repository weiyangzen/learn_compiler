# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterBankInfo.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterBankInfo.cpp`
- Purpose: defines SPIR-V register-bank selection behavior for GlobalISel.
- Important symbols: `getRegBankFromRegClass` maps `TYPERegClassID` to `TYPERegBank`; everything else maps to `IDRegBank`.
- Dependencies: generated register info/bank includes and `TargetRegisterClass`.
- Integration role: even though register bank selection is disabled, the backend still needs distinct banks so generated selection patterns and regclass checks behave correctly.
- Risks: the logic is intentionally minimal; if more register classes need distinct bank treatment later, this default-to-`IDRegBank` mapping may become too coarse.
- Study notes: comments explain the non-obvious reason this exists despite disabled RegBankSelect.
