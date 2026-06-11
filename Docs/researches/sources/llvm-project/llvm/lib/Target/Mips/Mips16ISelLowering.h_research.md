# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelLowering.h

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelLowering.h`
- Purpose: declaration of the Mips16-specific `TargetLowering`.
- Important symbols/configuration: overrides for misaligned access policy, custom inserter, tail-call eligibility, operand-list construction, and helper methods for Mips16 hard-float/cfg-expansion support.
- Dependencies: inherits from `MipsTargetLowering`.
- Integration role: defines the lowering surface Mips16 uses to override generic MIPS behavior.
- Risks: many private helpers encode ABI and pseudo-expansion conventions; changes in pseudo operand layout must stay synchronized with the `.cpp`.
- Study notes: useful as a checklist of Mips16 lowering extension points.
