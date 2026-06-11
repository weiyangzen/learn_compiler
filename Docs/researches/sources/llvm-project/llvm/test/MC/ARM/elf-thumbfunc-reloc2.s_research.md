# Research: sources/llvm-project/llvm/test/MC/ARM/elf-thumbfunc-reloc2.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/elf-thumbfunc-reloc2.s`
Purpose: checks relocatable Thumb `bl foo(PLT)` call encoding/relocation and that `foo`’s symbol value has bit 0 set. Important symbols are `foo` and `bar`, plus `.cantunwind` EH side effects; integration is `R_ARM_THM_CALL` relocation selection, symbol-value tagging, and coexistence with `.ARM.exidx` relocations; risk is mixed concerns in one test.
