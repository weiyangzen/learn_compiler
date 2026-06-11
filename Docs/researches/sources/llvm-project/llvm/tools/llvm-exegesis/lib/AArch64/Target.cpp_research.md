# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/AArch64/Target.cpp

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/AArch64/Target.cpp`
- Purpose: AArch64 target adapter for llvm-exegesis, handling register initialization, loop generation, target passes, architecture matching, and some operand randomization.
- Important symbols: many `load*Immediate` helpers synthesize `MCInst` sequences for GPR/FPR/predicate/system/pair/vector register classes; `ExegesisAArch64Target` overrides `setRegTo()`, `getDefaultLoopCounterRegister()`, `decrementLoopCounterAndJump()`, `getUnavailableRegisters()`, `matchesArch()`, `addTargetSpecificPasses()`, and `randomizeTargetMCOperand()`.
- Dependencies/integration: depends on AArch64 opcode/register definitions, generated `AArch64GenExegesis.inc`, and the generic `ExegesisTarget` framework; registered by `InitializeAArch64ExegesisTarget()`.
- Risks/study notes: several register classes are still TODO; many initializers assume zero or narrow immediates; operand randomization explicitly contains a “hacky fix” for unknown operands and warns that system instructions need opcode-specific handling for correctness.
