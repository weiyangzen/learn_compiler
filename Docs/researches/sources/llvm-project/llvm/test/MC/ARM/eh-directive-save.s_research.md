# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-save.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-save.s`
Purpose: extensive positive suite for `.save` encoding of GPR pops using EHABI opcodes `0xB1`, `0xA0`, `0xA8`, and `0x8000`, plus ordering relative to `r0-r3` pops. Important symbols are `func1a-e` through `func5a-b`; integration is unwind register-list canonicalization and opcode preference logic; risk is large expected-byte surface, but it is the best study file for `.save`.
