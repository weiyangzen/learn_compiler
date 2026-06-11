# Research: sources/llvm-project/llvm/test/MC/MachO/jcc.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/jcc.s`
Purpose: byte-level sanity test for all i386 conditional jump mnemonics to nearby forward labels. It checks the exact section data and requires no relocations. Integration role: instruction encoding coverage for aliases like `ja/jnbe`, `je/jz`, `jc/jb`, etc.
