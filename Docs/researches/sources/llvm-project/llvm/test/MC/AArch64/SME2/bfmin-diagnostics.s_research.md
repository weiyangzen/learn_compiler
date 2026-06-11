# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmin-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmin-diagnostics.s`
Negative parser coverage for `bfmin`, again enforcing tuple size/alignment rules, restricted scalar registers, and suffix consistency under `+sme2,+sve-b16b16`. The diagnostics are exact-string checked, so wording or punctuation adjustments in the assembler will require synchronized updates here.
