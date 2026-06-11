# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-align.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-align.yaml`
- Purpose: covers `p_align` computation.
- Rules: explicit `Align` wins; otherwise yaml2obj infers alignment from the maximum `AddressAlign` of sections spanned by the segment.
