# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/addp-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addp-diagnostics.s`
Negative diagnostics for predicated pairwise `addp`, emphasizing tied destination/source register requirements, element-width consistency, and restricted merge-predicate rules (`p0..p7`, `/m` only). It depends on both operand-tie checking and predicate-mode validation.
