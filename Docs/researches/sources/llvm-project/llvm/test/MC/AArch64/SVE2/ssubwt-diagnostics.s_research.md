# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubwt-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubwt-diagnostics.s`
Purpose: diagnostics for `ssubwt`, mirroring `ssubwb` but for top-half behavior. It preserves immediate operand-class rules indirectly via width checks and explicitly guards the `movprfx` hazard path.
