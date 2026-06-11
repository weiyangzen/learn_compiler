# Research: sources/llvm-project/llvm/test/Object/X86/obj2yaml-dup-symbol-name.s

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/X86/obj2yaml-dup-symbol-name.s`
Purpose: regression test for duplicate symbol/section naming during `obj2yaml` emission. The only visible content is a relocation against `.text`, and the expected YAML must still emit a normal relocation `Symbol: .text` plus a symbol entry `Name: .text`. Study note: this guards collision handling between section names and symbol names.
