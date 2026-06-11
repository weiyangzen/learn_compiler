# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/call-graph-profile-section.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/call-graph-profile-section.yaml`
- Purpose: covers `SHT_LLVM_CALL_GRAPH_PROFILE` creation across ELF32/ELF64 and little/big endian, plus raw `Content`, `Size`, and structured `Entries` modes.
- Important details: default `sh_link` points at `.symtab`, default `EntrySize` checked as `8`, weights are serialized endian-dependently, and `Entries` is mutually exclusive with `Content`/`Size`; study note: the comment says “entry size ... 16” while the checks assert `8`, so the file also documents a comment/check mismatch.
