# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/call-graph-profile-section.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/call-graph-profile-section.yaml`
Purpose: covers `SHT_LLVM_CALL_GRAPH_PROFILE` dumping across 32/64-bit and endian variants, plus many broken-link/size/entry-size cases. Important fields are `Link: .symtab`, `Entries` with `Weight`, and explicit `EntSize` when non-default; risk is deciding when to decode versus leave opaque `Content`, especially if section-to-symbol-table linkage is invalid.
