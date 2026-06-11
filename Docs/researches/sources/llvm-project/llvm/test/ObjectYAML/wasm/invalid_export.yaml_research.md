# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/invalid_export.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/invalid_export.yaml`
Purpose: negative validation that an export cannot reference an invalid function index. Integration is binary emission followed by reader-side rejection with `invalid function export`. Risk: missing cross-section index validation.
