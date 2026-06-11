# Research: sources/llvm-project/llvm/test/MC/AArch64/single-slash.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/single-slash.s`
Purpose: regression test that `/` inside an expression is division, not comment start.
Important symbols/configuration: `movz x0, #(32 / 2)` should print as `mov x0, #16`.
Dependencies/integration: parser tokenization and expression evaluation.
Risks/study notes: tiny lexical test; protects assembler comment grammar.
