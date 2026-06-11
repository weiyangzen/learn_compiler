# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-address.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-address.yaml`
- Purpose: documents how yaml2obj derives `p_vaddr` and `p_paddr` for empty segments and section-backed segments.
- Important rules: with included sections, defaults come from section placement; if `VAddr` is explicit, `PAddr` defaults to the same value unless separately overridden.
