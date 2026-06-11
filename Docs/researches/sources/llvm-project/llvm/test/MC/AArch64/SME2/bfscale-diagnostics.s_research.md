# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfscale-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfscale-diagnostics.s`
Negative tests for `bfscale` with `+sme2,+sve-bfscale`. Besides ordinary list cardinality/alignment and restricted `z0.h..z15.h` single-vector constraints, this file makes an extra invariant visible: source grouped operands must match the destination register list (`operand must match destination register list`). Integration role is to pin validator behavior for both list-single and list-list forms. Risk is semantic coupling between destination identity and source validation, which is easy to break during assembler matcher refactors.
