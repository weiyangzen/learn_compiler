# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/elem_section.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/elem_section.yaml`
Purpose: round-trip element segments with different offset expressions. Important symbols are `TABLE`, `ELEM`, `FUNCREF`, and offsets using both `I32_CONST` and `GLOBAL_GET`. Risk: expression decoding in non-code contexts.
