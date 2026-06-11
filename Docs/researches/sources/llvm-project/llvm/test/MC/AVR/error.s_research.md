# Research: sources/llvm-project/llvm/test/MC/AVR/error.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/error.s`
Purpose: targeted negative tests for AVR operand validity and CPU-feature gating, including avrtiny register restrictions, bad `ldi` destination, and `lpm` feature requirements. Important configuration is separate `avrtiny` and `avr2` runs. Risk is low but it documents backend-specific register classes clearly.
