# Research: sources/llvm-project/llvm/test/tools/llvm-nm/wasm/weak-symbols.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-nm/wasm/weak-symbols.yaml`
Purpose: tests weak defined and weak undefined wasm symbols. Important symbols/configuration: linking symbol table marks data/function/global as `BINDING_WEAK`, with some also `UNDEFINED`; expected nm output uses `W` for defined weak and lowercase `w` for undefined weak. Dependencies/integration: symbol binding propagation from wasm linking metadata to nm display. Risks/study notes: distinguishes defined/undefined weak casing, matching traditional nm semantics.
