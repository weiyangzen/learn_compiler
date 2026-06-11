# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehi-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehi-diagnostics.s`
Purpose: negative validation for unsigned `whilehi`. Symbols/config: same malformed pattern and `pn`/pair checks as other `while*` diagnostics. Deps/integration: parser/type-check coverage for unsigned relational predicate generation. Risks/study: unsigned and signed variants should only differ in opcode choice, not operand grammar.
