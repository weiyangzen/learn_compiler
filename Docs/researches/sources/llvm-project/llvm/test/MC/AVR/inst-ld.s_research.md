# Research: sources/llvm-project/llvm/test/MC/AVR/inst-ld.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-ld.s`
Broader load-addressing regression for `ld` with `X/Y/Z`, postincrement, and predecrement under `-mattr=sram`. Important behavior: disassembly canonicalizes `ld Y`/`ld Z` to `ldd Y+0`/`ldd Z+0`; integration role is parser/encoder/disassembler normalization across address modes.
