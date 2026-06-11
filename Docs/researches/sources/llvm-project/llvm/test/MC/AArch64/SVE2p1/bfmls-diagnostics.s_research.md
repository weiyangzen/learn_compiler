# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmls-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmls-diagnostics.s`
Negative test for BF16 multiply-subtract. It mirrors `bfmla-diagnostics.s`: lane range, restricted lane-source register bank, width rules, and predicated movprfx hazard.

Integration role: parser and hazard regression coverage. Study note: the symmetry with `bfmla` makes it easy to spot whether a change accidentally affects only one mnemonic.
