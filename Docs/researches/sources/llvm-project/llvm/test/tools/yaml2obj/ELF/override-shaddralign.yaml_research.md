# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shaddralign.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shaddralign.yaml`
- Purpose: verifies `ShAddrAlign` overrides the header field independently of actual placement, which still follows `AddressAlign`.
- Study note: this is a “header lies about layout” test; file size and section offsets stay driven by real placement rules.
