# Research: sources/llvm-project/llvm/test/MC/MachO/lcomm-attributes.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/lcomm-attributes.s`
Purpose: verifies `.lcomm` and `.zerofill` preserve external visibility when preceded or followed by `.globl`. Symbols `sym_lcomm_ext_A/B` and `sym_zfill_ext_A/B` all end up as extern section symbols in `__bss`. Study note: the file explicitly notes LLVM intentionally differs from Darwin `as` for one ordering case.
