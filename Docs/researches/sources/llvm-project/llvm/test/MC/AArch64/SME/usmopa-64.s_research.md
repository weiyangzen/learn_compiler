# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/usmopa-64.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmopa-64.s`
Positive `usmopa` test for `.d` destinations under `+sme-i16i64`. It mirrors the 32-bit file structurally while moving to halfword sources and the extended tile range `za0-za7.d`. Integration role is mixed-sign 16-bit outer-product accumulation coverage.
