# Research: sources/llvm-project/llvm/test/MC/MachO/indirect-symbols.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/indirect-symbols.s`
Purpose: comprehensive test of Mach-O indirect symbol table emission for symbol stubs and non-lazy symbol pointers. It mixes undefined externals (`_a`, `_d`), absolute aliases (`_c`, `_f`), and local section symbols (`_b`, `_e`) to verify indirect-symbol index entries such as `0x80000000` and `0xC0000000`. Integration role: key coverage for stub/pointer section metadata, not relocations.
