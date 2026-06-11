# Research: sources/llvm-project/llvm/test/TableGen/incompatible-field-override.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/incompatible-field-override.td`
Regression test for bad field redeclaration. `Y : X` changes `F` from `int` to `string`, which should produce a clean incompatibility error rather than leaving a null `Value` and crashing later when `D = !add(F,1)` is resolved. It targets a specific null-pointer/assertion bug.
