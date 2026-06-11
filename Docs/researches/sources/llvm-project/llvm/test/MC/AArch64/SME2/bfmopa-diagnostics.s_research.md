# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmopa-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmopa-diagnostics.s`
Negative tests for `bfmopa` with `+sme-b16b16`. The important visible rules are restricted predicates `p0..p7` without element suffix, valid ZA tile selection (`za1.h` accepted, `za2.h` rejected here), and BF16 element-width matching across the vector operands. Integration role is strict diagnostic locking for the masked outer-product accumulator form. Risk: tile-validity semantics are only observable through examples here, so future readers need companion positive tests to infer the complete legal set.
