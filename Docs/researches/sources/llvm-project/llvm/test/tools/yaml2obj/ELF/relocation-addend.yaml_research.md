# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-addend.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-addend.yaml`
- Purpose: documents accepted relocation addend syntax and numeric ranges for ELF64 and ELF32 `SHT_RELA`.
- Important details: decimal negatives are accepted down to signed minimum, positive values are accepted up to unsigned maximum, negative hex is rejected, and invalid/out-of-range tokens fail parse before emission.
