# Research: sources/llvm-project/llvm/test/TableGen/HwModeSelect.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/HwModeSelect.td`
Purpose: negative test for `HwModeSelect`-derived classes with mismatched mode/object list lengths. Important symbols are `TestMode1/2` and `BadDef : ValueTypeByHwMode<...>`; dependency is core TableGen validation. Integration role: expects assertion-backed diagnostics during `-gen-dag-isel`. Risk/study note: this is about structural definition integrity, not target semantics.
