# Research: sources/llvm-project/llvm/test/MC/ARM/reloc-directive.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/reloc-directive.s`
Positive `.reloc` directive test across little- and big-endian ARMv7 Linux. It covers symbolic and numeric addends, ELF relocation-name aliases (`BFD_RELOC_*`), and verifies that ARM `Elf32_Rel` stores no explicit addend in `.data`. This is a concentrated study file for manual relocation injection behavior.
