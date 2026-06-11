# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4ekey-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4ekey-diagnostics.s`
Purpose: negative validation for `sm4ekey`, rejecting non-`.s` widths and disallowing both predicated and plain `movprfx` before the instruction. Integration role is semantic coverage for the SM4 key schedule instruction. Study note: unlike `sm4e`, there is no destination/source aliasing rule in the diagnostics, so the interesting constraints are width and prefix legality.
