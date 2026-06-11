# Research: sources/llvm-project/llvm/test/MC/WebAssembly/weak.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/weak.s`
Purpose: minimal weak-symbol test for one hidden weak function and one weak undefined data symbol. Important symbols are `weak_function` and `weak_external_data`; YAML checks the linking symbol table flags `BINDING_WEAK`, `VISIBILITY_HIDDEN`, and `UNDEFINED`. Risk: narrow but exact metadata check. Study note: unlike `weak-alias.s`, this test does not involve aliases or multiple symbols sharing one definition.
