# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/str-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/str-diagnostics.s`
Negative test for SME `str za[...]` matrix-row store syntax. It validates that only bare `za` is accepted as the matrix operand, selector registers stay in `w12-w15`, selector offsets are `[0,15]`, memory operands are base-only or `#imm, mul vl`, and the selector offset must match the `mul vl` immediate or the instruction is flagged unpredictable. The mismatch case is especially important integration coverage because it checks semantic coupling between two operands, not just local parsing.
