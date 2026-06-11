# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-symbols.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-symbols.yaml`
- Purpose: tests explicit `DynamicSymbols` handling, implicit `.dynsym`/`.dynstr` insertion/order, and dynamic symbol binding display through `llvm-nm --dynamic`.
- Risks: dynamic symbols may reference sections by numeric index, invalid numeric indices only produce consumer warnings, and unknown named sections are hard errors during yaml2obj parsing.
