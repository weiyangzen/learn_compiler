# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/mad.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mad.s`
Purpose: positive tests for `mad` on `.b/.h/.s/.d` plus MOVPRFX-compatible sequences. Integration role is to pin encodings for predicated destructive multiply-add and verify canonical disassembly. Risk: because MOVPRFX legality matters for destructive ternary ops, this file helps guard the prefix-state machine.
