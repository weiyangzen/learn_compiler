# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips.h

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips.h`
- Purpose: public top-level backend header exposing MIPS pass factories, selector creation, and a few opcode classification macros.
- Important symbols/configuration: macros `IsMFLOMFHI` and `IsDIVMULT`; declarations for passes such as `createMicroMipsSizeReducePass`, `createMipsDelaySlotFillerPass`, `createMipsExpandPseudoPass`; pass initializers for legacy registration.
- Dependencies: includes `MipsMCTargetDesc.h` and `llvm/Target/TargetMachine.h`; consumers depend on generated `Mips::` opcode enums and pass implementations across the target.
- Integration role: central declaration point used by backend components to construct and register MIPS-specific passes and the GlobalISel instruction selector.
- Risks: macro-based classification is untyped and easy to misuse; visible duplicate forward declaration of `MipsTargetMachine` suggests minor header hygiene debt.
- Study notes: use this as the index of backend passes and cross-reference each factory to the implementation file.
