# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header.yaml`
- Purpose: general segment-construction test for `ProgramHeaders`, including PT_LOAD and GNU-specific segment types.
- Important rules: `FirstSec`/`LastSec` must be supplied together, missing or reversed section/fill ranges error, empty segments are allowed, and spans include all sections and fills between the endpoints in YAML order.
