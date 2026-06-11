# Research: sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-obj-errors.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-obj-errors.s`
Purpose: object-layout negative test for `ldr =...` when the eventual constant pool is out of PC-relative range. Important symbols are label `foo`, a single `ldr r0, =0x12345678`, and `.space 8000`; the error arises only at object writing, not parse time. Integration role is late fixup/range validation for pseudo-generated literal loads.
