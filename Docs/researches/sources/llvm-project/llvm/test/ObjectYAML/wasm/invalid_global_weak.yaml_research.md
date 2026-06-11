# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/invalid_global_weak.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/invalid_global_weak.yaml`
Purpose: negative validation that undefined weak globals in the `linking` symbol table are not accepted. Important symbols are `Kind: GLOBAL` and `Flags: [ BINDING_WEAK, UNDEFINED ]`. Study note: this checks semantic constraints in the linker metadata layer, not the core module format.
