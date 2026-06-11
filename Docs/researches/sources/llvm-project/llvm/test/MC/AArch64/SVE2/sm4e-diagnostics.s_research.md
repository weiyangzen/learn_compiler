# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4e-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4e-diagnostics.s`
Purpose: negative tests for SM4 encryption round `sm4e` under `+sve2-sm4`, enforcing destination/source aliasing, `.s`-only widths, and MOVPRFX incompatibility. Integration role is validator coverage for SVE crypto instructions with stricter operand semantics. Study note: the file makes it clear `sm4e` is state-transforming in-place because operand 1 must match the destination.
