# Research: sources/llvm-project/llvm/test/MC/MachO/bad-reloc.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/bad-reloc.s`
Purpose: tiny negative test for unsupported relocation expressions on Darwin x86_64. `.quad (0 - undef)` must fail. Integration role: protects a very small but easy-to-regress error path.
