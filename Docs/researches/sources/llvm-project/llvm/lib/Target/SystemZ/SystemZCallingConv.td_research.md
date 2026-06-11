# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZCallingConv.td

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZCallingConv.td`
Purpose: declarative calling-convention specification for ELF, XPLINK64, GHC, returns, arguments, and callee-saved sets. Important symbols/configuration: delegates by subtarget (`isTargetELF`, `isTargetXPLINK64`), defines register/stack assignment for ints/floats/vectors/f128, special SwiftSelf/SwiftError handling, vector register conventions, XPLINK stack reservation policy, and CSR sets including vector-enabled variants. Dependencies/integration: references custom C++ handlers from `SystemZCallingConv.h` and generated code is used by lowering/legalization and prologue/epilogue code. Risks/study notes: several rules intentionally deviate for ABI-noncompliant internal codegen flexibility; readers should separate “ABI-compliant preferred register” from “fallback/internal alternate registers”.
