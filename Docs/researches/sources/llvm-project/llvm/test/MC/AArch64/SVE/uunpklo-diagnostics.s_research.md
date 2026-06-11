# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpklo-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpklo-diagnostics.s`
Negative counterpart for `uunpklo`, again validating only legal widening pairs and MOVPRFX incompatibility. Integration role is narrow but useful: it protects parser width tables and movprfx hazard classification for a unary widening op.
