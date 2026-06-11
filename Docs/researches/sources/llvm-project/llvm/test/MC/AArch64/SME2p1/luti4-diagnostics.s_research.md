# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti4-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti4-diagnostics.s`
Negative validation for `luti4`, analogous to `luti2-diagnostics.s` but with tighter lane bounds: `[0,3]` on 2-vector forms and `[0,1]` on 4-vector forms. It also checks the 4-register destination-list alignment rule with `{z1.s-z4.s}`. Integration role is parser regression coverage for the stricter lookup-width variant.
