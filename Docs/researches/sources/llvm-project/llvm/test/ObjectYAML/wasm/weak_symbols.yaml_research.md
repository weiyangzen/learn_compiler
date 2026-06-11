# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/weak_symbols.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/weak_symbols.yaml`
Purpose: verify weak function/global symbols in the WASM `linking` section alongside matching exports. Important symbols are `Flags: [ BINDING_WEAK ]` and symbol kind-specific index fields. Study note: this is the positive counterpart to `invalid_global_weak.yaml`.
