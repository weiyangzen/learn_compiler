# Research: sources/llvm-project/llvm/test/MC/MachO/direction_labels.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/direction_labels.s`
Purpose: verifies numeric forward/backward direction labels (`10b`, `0f`, `11f`, etc.) assemble correctly with no relocations and only the outer symbol `direction_labels` visible. Integration role: parser/symbol-table sanity test for local numeric labels on Mach-O. Risk is low but syntax handling is shared and easy to destabilize.
