# Research: sources/llvm-project/llvm/test/Object/multiple-sections.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/multiple-sections.yaml`
Purpose: ensures `yaml2obj` and `llvm-readobj` tolerate multiple sections of the same logical type instead of treating them as duplicates/errors. Important visible section types are duplicated `SHT_SYMTAB`, `SHT_GNU_versym`, `SHT_GNU_verdef`, `SHT_GNU_verneed`, `SHT_LLVM_CALL_GRAPH_PROFILE`, and `SHT_LLVM_ADDRSIG`; integration is `llvm-readobj -a --cg-profile --addrsig`. Study note: this is a robustness test for section iteration code that must not assume uniqueness by type.
