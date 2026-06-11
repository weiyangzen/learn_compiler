# Research: sources/llvm-project/llvm/test/TableGen/inhibit-pset.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/inhibit-pset.td`
Register-info test for suppressing pressure-set generation on one class while still generating it for another overlapping class. `XR32` disables `GeneratePressureSet`, but `GPR32_AND_XR32` and the imported `GPR32` still lead to exactly one visible pset. It checks pset filtering logic in mixed-class targets.
