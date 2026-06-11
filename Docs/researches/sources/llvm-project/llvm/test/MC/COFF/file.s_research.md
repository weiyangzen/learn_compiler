# Research: sources/llvm-project/llvm/test/MC/COFF/file.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/file.s`
Purpose: tests `.file` COFF debug/file symbols, including multiple auxiliary entries and round-tripping through asm output. Important configuration is three `.file` directives of different lengths and both `llvm-objdump -t` and `llvm-readobj --symbols`; integration is `.file` aux-record packing in COFF symbol tables, with risk around string padding/splitting across aux entries.
