# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/str.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/str.s`
Purpose: positive tests for storing `zt0`.
Important symbols/configuration: covers base-register forms `[x0]`, `[x10]`, `[x13]`, `[sp]`, with full encoding/disassembly/feature-gate checks.
Dependencies/integration: touches the dedicated SME2 `zt0` register syntax, encoder, and printer.
Risks/study notes: minimal operand space means this file mostly locks special-register spelling and opcode stability.
