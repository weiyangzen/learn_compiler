# Research: sources/llvm-project/llvm/test/MC/MachO/alias.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/alias.s`
Purpose: minimal regression for chained local aliases in relocations. `l_b = l_a` and `l_c = l_b`, then `.long l_c`, must still produce a relocation against `l_c`. Risk: alias collapsing could accidentally rewrite away the user-visible symbol chosen for relocation emission.
