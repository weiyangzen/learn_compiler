# Research: sources/llvm-project/llvm/test/MC/AVR/dwarf-asm-no-code.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/dwarf-asm-no-code.s`
Purpose: ensures an AVR assembly file containing only data does not generate code-related DWARF relocations or ranges, though `.debug_line` still exists. Important setup is `-g` with a `.data` section and no `.text`. Integration role is debug-info emission policy for pure-data assembly.
