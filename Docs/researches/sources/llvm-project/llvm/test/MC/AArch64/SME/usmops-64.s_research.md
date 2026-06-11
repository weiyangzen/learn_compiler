# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/usmops-64.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmops-64.s`
Positive `usmops` test for `.d` destinations with `+sme-i16i64`. It captures the halfword-source mixed-sign opcode encodings and disassembly while preserving the same operand constraints as the related `usmopa` file. Integration role is the final 64-bit member of the mixed-sign outer-product family in this subset.
