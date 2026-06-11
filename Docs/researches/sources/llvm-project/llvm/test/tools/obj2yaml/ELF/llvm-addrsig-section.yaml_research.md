# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/llvm-addrsig-section.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/llvm-addrsig-section.yaml`
Purpose: validates `SHT_LLVM_ADDRSIG` decoding as symbol-name lists when possible, raw numeric indices when unresolved, and full raw `Content` when any ULEB128 entry is malformed. Important fields are `Link: .symtab` and `Symbols`; risk is mixed-mode decoding where one bad entry should poison the whole structured view.
