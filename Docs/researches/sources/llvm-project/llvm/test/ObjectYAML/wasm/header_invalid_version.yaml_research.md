# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/header_invalid_version.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/header_invalid_version.yaml`
Purpose: negative test that a WASM binary with `Version: 2` is rejected by `obj2yaml`. Risk area is version gating in the WASM reader. This is the strict counterpart to `header.yaml`.
