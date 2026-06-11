# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl-diagnostics.s`
Negative diagnostics for four-operand `bsl`, covering width mismatches, tied destination/source-1 rule, and predicated-MOVPRFX hazards. It relies on the parser enforcing the unusual operand tie in addition to width uniformity.
