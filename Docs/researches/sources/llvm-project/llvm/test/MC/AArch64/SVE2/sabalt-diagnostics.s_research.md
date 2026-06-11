# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalt-diagnostics.s`
Purpose: negative validation for `sabalt`, structurally identical to `sabalb-diagnostics.s` but for the top-half variant. Integration role is semantic coverage for the sibling opcode. Study note: bottom/top differences are encoded, not semantic, so diagnostics are shared.
