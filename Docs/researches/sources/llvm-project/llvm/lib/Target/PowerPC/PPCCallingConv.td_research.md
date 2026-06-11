# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCCallingConv.td

Source group: `group-006546-975df2f114e5`
Grouped report: `Docs/researches/groups/group-006546-975df2f114e5_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCCallingConv.td`
- Purpose: declarative ABI specification for PowerPC argument/return lowering and callee-saved register sets.
- Important symbols/configuration: helper predicates `CCIfSubtarget`, `CCIfNotSubtarget`, and PPCFP128 origin checks; return conventions `RetCC_PPC`, `RetCC_PPC_Cold`, `RetCC_PPC64_ELF_FIS`; argument conventions `CC_PPC64_ELF`, `CC_PPC64_ELF_FIS`, `CC_PPC32_SVR4`, `CC_PPC32_SVR4_VarArg`, `CC_PPC32_SVR4_ByVal`; many `CSR_*` definitions for SVR4, AIX, Altivec, SPE, coldcc, and VSRP variants.
- Integration role: compiled by TableGen into `PPCGenCallingConv.inc`; custom helper names here bind directly to the C++ routines in `PPCCallingConv.cpp`.
- Dependencies: subtarget feature queries such as `isPPC64()`, `hasAltivec()`, `hasSPE()`, and `useSoftFloat()`, plus generic calling-convention TableGen actions like `CCAssignToReg`, `CCAssignToStack`, `CCPromoteToType`, `CCDelegateTo`, and `CCPassByVal`.
- Risks: this is dense ABI policy. Small edits can change register allocation, stack layout, varargs behavior, or preserved-register masks across multiple OS/CPU variants. String-based helper references also create a loose coupling to the C++ side.
- Study notes: the most useful reading order is `RetCC_PPC`, `CC_PPC64_ELF`, `CC_PPC32_SVR4_Common`/`CC_PPC32_SVR4`, then the `CSR_*` blocks.
