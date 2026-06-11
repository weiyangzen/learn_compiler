# Research: sources/llvm-project/llvm/test/MC/RISCV/tail-call-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/tail-call-invalid.s`
Purpose: negative coverage for `tail` pseudo syntax. Important symbols/config: operand must be a bare symbol name; `%pcrel_*`, `%hi/%lo`, numeric operands, and `@` suffixes other than deprecated/ignored `@plt` are rejected. Dependencies/integration: tests pseudo parser restrictions and diagnostic wording; risk/study note: guards against accepting reloc-expression forms that should be internal to expansion.
