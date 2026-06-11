# Research: sources/llvm-project/llvm/test/tools/llvm-ml/named_operators.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/named_operators.asm`
Purpose: tests named MASM operators in data initializers and code expressions. Important symbols/configuration: `NOT`, `OR`, `AND`, relational ops `EQ/NE/LT/LE/GT/GE`, `XOR`, `SHL`, `SHR`, all with mixed case. Dependencies/integration: expression parser and constant folder. Risks/study notes: relational operators yield `-1` for true, not `1`, which is a MASM-specific semantic the checks make explicit.
