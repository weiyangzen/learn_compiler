# Research: sources/llvm-project/llvm/tools/llvm-readtapi/DiffEngine.h

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readtapi/DiffEngine.h`
- Purpose: defines the diff data model and `DiffEngine` API for TAPI comparison.
- Key symbols/config: enums `InterfaceInputOrder` and `DiffAttrKind`; base `AttributeDiff`; payload types `DiffOutput`, `DiffScalarVal`, `SymScalar`, `DiffStrVec`, `DiffSymVec`, and `InlineDoc`; `DiffEngine` stores LHS/RHS `InterfaceFile *`.
- Integration, risks, study notes: this file explains the RTTI scheme used by the implementation; understanding `Kind` tags and per-target vector nodes makes the `.cpp` much easier to follow.
