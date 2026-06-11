# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/event_section.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/event_section.yaml`
Purpose: validate tag/event support in WASM YAML, including tag relocations and linking symbols. Important symbols are `TAG`, `TagTypes`, `R_WASM_TAG_INDEX_LEB`, and a `linking` symbol of `Kind: TAG`. Study note: it also shows numeric relocation type `10` canonicalized back to the named relocation.
