# Research: sources/llvm-project/llvm/test/MC/WebAssembly/tag-section.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/tag-section.s`
Purpose: basic object-section coverage for Wasm tags under `+exception-handling`. Important symbols are `my_exception`, `test_throw0`, and `test_throw1`; YAML and `llvm-readobj -S` checks validate the TAG section, `R_WASM_TAG_INDEX_LEB` relocations in CODE, and a TAG symbol entry in the linking custom section. Risk: section offset/size values are exact. Study note: the tag’s signature type is separate from the throwing functions’ own function signatures.
