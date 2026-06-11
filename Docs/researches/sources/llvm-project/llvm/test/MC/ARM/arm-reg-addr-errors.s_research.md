# Research: sources/llvm-project/llvm/test/MC/ARM/arm-reg-addr-errors.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-reg-addr-errors.s`
Purpose: negative coverage for illegal register classes in address operands and shifted-register positions. Important symbols/config: bad uses of `s`, `d`, `q`, and `cpsr` in `ldr/add/ldrd`; dependencies/integration: ARM operand-class validation, especially GPR-only address forms; study note: this file is a quick map of where SIMD/system registers must not leak into scalar addressing syntax.
