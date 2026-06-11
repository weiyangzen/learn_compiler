# Research: sources/llvm-project/llvm/test/tools/llvm-nm/wasm/imports.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-nm/wasm/imports.yaml`
Purpose: tests `llvm-nm` display of wasm undefined imports for function/global/data. Important symbols/configuration: imports `fimport`, `gimport`, and undefined data symbol `dimport` in `linking` symbol table. Dependencies/integration: validates undefined wasm symbols map to nm `U`. Risks/study notes: data undefineds exist only in the linking symbol table, not the core import section, so this checks metadata merging.
