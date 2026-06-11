# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/darwin-ARM-reloc.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/darwin-ARM-reloc.s`
Purpose: end-to-end object layout test for ARM Mach-O relocations, symbols, sections, and load-command metadata. It exercises `bl` relocations to `_printf` and `_f0`, plus a `SECTDIFF/PAIR` relocation for `Lsc0_0 - Ld0_0`. Integration role: broad ABI conformance test for 32-bit ARM Darwin object emission.
