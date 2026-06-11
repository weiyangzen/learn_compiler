# Research: sources/llvm-project/llvm/lib/Target/X86/GISel/X86RegisterBankInfo.cpp

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86RegisterBankInfo.cpp`
- Purpose: implements X86 register-bank selection for GlobalISel, deciding whether generic values/instructions should live in GPR, FP/PSR, or vector banks.
- Important symbols: constructor validates generated bank setup; FP inference helpers `isFPIntrinsic`, `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`; mapping builders `getPartialMappingIdx`, `getInstrPartialMappingIdxs`, `getInstrValueMapping`, `getSameOperandsMapping`, `getInstrMapping`, and `getInstrAlternativeMappings`.
- Mapping policy highlights: scalar integers/pointers map to GPR sizes; scalar FP maps to SSE-backed FP banks when supported, otherwise PSR/x87-like banks; vectors map by bit-width. Loads/stores are context-sensitive and may switch to FP banks by inspecting producer/consumer instructions.
- Integration role: bridges generic opcodes to generated register-bank tables from `X86GenRegisterBank.inc` / `X86GenRegisterBankInfo.def`, and uses `X86Subtarget` features (`hasSSE1`, `hasSSE2`) plus `MachineRegisterInfo` types.
- Risks/study notes: several paths `llvm_unreachable` on unsupported sizes or operand layouts, so new LLT shapes/opcodes require explicit updates; FP inference is heuristic and recursive with `MaxFPRSearchDepth=2`, which limits compile-time but can misclassify ambiguous PHI/copy chains.
