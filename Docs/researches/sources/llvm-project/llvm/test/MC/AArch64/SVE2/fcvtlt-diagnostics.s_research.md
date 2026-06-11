# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtlt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtlt-diagnostics.s`
Purpose: negative coverage for widening FP convert `fcvtlt`. It rejects all invalid width combinations, flags `/z` use here as requiring newer `sve2p2/sme2p2`, restricts predicates to `p0..p7`, and checks MOVPRFX incompatibility. Integration role is feature/operand discrimination around a conversion instruction that has nearby ISA variants; risk is that future feature aliasing could change the exact diagnostic from “invalid operand” to feature-specific rejection. Study note: the `/z` diagnostic is informative because it hints at a different ISA revision rather than a plain syntax error.
