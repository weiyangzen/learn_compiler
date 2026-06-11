# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/usmops-32.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmops-32.s`
Positive assembler test for `usmops` into `za?.s`. It follows the same family template as `usmopa-32.s` but with non-accumulate opcode bytes, enforcing encoding and disassembly stability under `+sme`. Study note: these repetitive family files are effectively opcode tables encoded as tests.
