# Research: sources/llvm-project/llvm/test/MC/AArch64/noneon-diagnostics.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/noneon-diagnostics.s`
Purpose: negative test ensuring NEON floating multiply-add/subtract instructions are rejected when `-neon`.
Important symbols/configuration: `not llvm-mc -mattr=-neon`; tests both standard and dotted alias syntax (`fmls.4s`).
Dependencies/integration: covers parser acceptance up to feature validation, and verifies consistent diagnostic formatting for repeated failures.
Risks/study notes: only samples `fmla`/`fmls`; if alias coverage expands elsewhere, this file will not catch it.
