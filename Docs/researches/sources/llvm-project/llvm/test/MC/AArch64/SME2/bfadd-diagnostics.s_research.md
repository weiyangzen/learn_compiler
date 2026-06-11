# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfadd-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfadd-diagnostics.s`
Negative parser/diagnostic coverage for `bfadd` under `+sme-b16b16`, anchored with `[[ @LINE-1 ]]` checks against exact assembler messages. It validates index ranges `[0,7]`, selector-register range `[w8,w11]`, vector-list size/alignment for `vgx2` and `vgx4`, and suffix compatibility; the main risk is brittleness to wording changes in diagnostics rather than opcode changes.
