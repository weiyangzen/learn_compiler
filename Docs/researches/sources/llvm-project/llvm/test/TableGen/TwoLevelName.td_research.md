# Research: sources/llvm-project/llvm/test/TableGen/TwoLevelName.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/TwoLevelName.td`
Name-pasting and nested multiclass expansion test. `OT1`..`OT5` build vector type records such as `_v16i8`, `_v32i16`, `_v64i16` through `defm` layering and `NAME` substitution; checks confirm final names and field values. Risk covered is incorrect multi-level name composition.
