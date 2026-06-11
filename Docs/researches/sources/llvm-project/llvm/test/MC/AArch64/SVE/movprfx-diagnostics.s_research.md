# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/movprfx-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/movprfx-diagnostics.s`
Purpose: targeted diagnostics for `movprfx` prefix legality. It checks invalid suffixed unpredicated forms, destination mismatch with following destructive ops, non-destructive use of destination in later operands, predicate mismatch, element-size mismatch, rejection of predicated prefixes before non-predicated ops, and correct one-instruction prefix scoping after failure. Risk: this file documents the assembler’s movprfx state machine more directly than any mnemonic-specific test.
