# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetTransformInfo.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetTransformInfo.cpp`
Purpose: provides SPARC-specific target transform info for popcount and register-file characteristics.

Important symbols/configuration: `getPopcntSupport` returns fast hardware only if subtarget `usePopc()` is true. `getRegisterClassForType` distinguishes scalar float/double, fp128, vector, and general-purpose classes. `getNumberOfRegisters` reports 26 GPRs after discounting reserved special registers, 32 FPRs, 16 FP128 registers, and 0 vector registers. `getRegisterBitWidth` reports scalar width as 64 or 32 by ABI and zero vector width.

Dependencies/integration: consumed by mid-end cost modeling and vectorization heuristics through `SparcTTIImpl`. Comments explicitly admit VIS vector capabilities are not yet modeled as usable vector registers.

Risks: returning zero vector capacity/width effectively disables many vector optimizations even when VIS exists. The 26-GPR estimate is a heuristic and may diverge from actual reserve policy under `sparc-reserve-app-registers`.

Study notes: this file documents current optimizer-facing limitations more than hardware capability.
