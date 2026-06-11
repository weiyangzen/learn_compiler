# Research: sources/llvm-project/llvm/test/MC/ARM/macho-relocs-with-addend-invalid.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/macho-relocs-with-addend-invalid.s`
Purpose: negative tests for Mach-O branch relocations with addends that are out of range or misaligned. Important symbols are `_foo1`..`_foo9`, `b/bl/blx/ble/beq` with large positive/negative addends, and explicit alignment edge cases. Integration role is Mach-O relocation validation at object emission; risk is arithmetic off-by-one or alignment rule regressions, especially for `blx`.
