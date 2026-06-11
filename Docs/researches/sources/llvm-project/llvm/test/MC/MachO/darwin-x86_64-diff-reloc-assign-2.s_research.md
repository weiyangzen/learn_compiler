# Research: sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-diff-reloc-assign-2.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-diff-reloc-assign-2.s`
Purpose: regression ensuring differences of labels assigned to the same location fold to zero without relocations. `L_var2 - L_var1` and `L_var4 - L_var3` are both same-address expressions. Study note: protects against spurious reloc creation after `.set`/location assignments.
