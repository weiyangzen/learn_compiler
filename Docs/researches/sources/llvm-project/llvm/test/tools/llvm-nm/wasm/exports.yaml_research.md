# Research: sources/llvm-project/llvm/test/tools/llvm-nm/wasm/exports.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-nm/wasm/exports.yaml`
Purpose: tests `llvm-nm` display of wasm-defined function/global/data symbols using the `linking` custom section. Important symbols/configuration: exported function `fexport`, global `gexport`, data segment `dexport`; strict whitespace checks exact output. Dependencies/integration: joins wasm symbol-table entries with code/global/data sections to compute nm type letters and addresses. Risks/study notes: data symbol address `00000000` vs function/global `00000001` reflects wasm indexing/address conventions, not source order.
