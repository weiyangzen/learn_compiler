# Research: sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr_aliases-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr_aliases-diagnostics.s`
Purpose: negative diagnostics for alias mnemonics layered on `cmpbr`. Important aliases are `cbge`, `cbhs`, `cble`, and `cbls`, with checks focused on the alias-specific immediate ranges (`[1,64]` or `[-1,62]`) and an operand-kind mismatch case. Dependencies/integration: `llvm-mc -mattr=+cmpbr`. Risks/study notes: shows that aliases rewrite immediates, so their legal ranges differ from the base forms.
