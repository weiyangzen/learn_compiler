# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmla.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmla.s`
Very broad positive encode/decode test for `fmla`, covering scalar-vector, indexed-lane, and vector-list pair forms, each in `vgx2` and `vgx4` variants. Important symbols are the many normalized pretty-printed forms, including wraparound register lists like `{ z31.h, z0.h }`, which verify parser acceptance of architectural list semantics. Integration role is end-to-end MC coverage for one of the densest SME2p1 opcode families; main risk is readability and maintenance because the file is exhaustive but repetitive.
