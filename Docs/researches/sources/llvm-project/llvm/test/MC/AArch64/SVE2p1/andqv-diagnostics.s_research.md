# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/andqv-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/andqv-diagnostics.s`
Negative test for `andqv`, another SVE2p1 reduction into `v`. It checks restricted predicates, invalid destination register classes, and invalid element-width pairings.

Integration role: validates the mixed `v`/`p`/`z` operand contract. Study note: these `*qv` diagnostics all share the same parser rules, so differences are mostly in opcode selection.
