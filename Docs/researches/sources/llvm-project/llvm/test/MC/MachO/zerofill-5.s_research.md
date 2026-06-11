# Research: sources/llvm-project/llvm/test/MC/MachO/zerofill-5.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/zerofill-5.s`
Purpose: x86_64 zerofill placement test with prior aligned text. Important symbols/configuration: `.text` aligned to `3`, one `.long 2`, then `.zerofill __DATA,__bss,_g0,8,3`, placing `_g0` at `0x8`. Integration role: covers 64-bit segment/header accounting for zero-fill sections; risk is wrong address rounding or segment `filesize`/`vmsize` mismatch.
