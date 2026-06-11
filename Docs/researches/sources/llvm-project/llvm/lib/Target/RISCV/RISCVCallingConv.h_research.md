# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVCallingConv.h

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCallingConv.h`
- Purpose: public declaration surface for the custom RISC-V calling-convention hooks and exported helper `RISCV::getArgGPRs`.
- Important symbols: `CC_RISCV`, `RetCC_RISCV`, `RISCV::getArgGPRs`.
- Dependencies: `RISCVBaseInfo.h` for ABI enum/register types and `CallingConvLower.h` for `CCAssignFn`.
- Integration role: included by lowering code that needs the target-specific CC functions or ABI-selected argument GPR list.
- Risks: interface is intentionally small; any mismatch between declarations here and specialized behavior in the `.cpp` will surface late in lowering.
- Study notes: this file only exposes the generic entry points; most policy is intentionally private to the implementation file.
