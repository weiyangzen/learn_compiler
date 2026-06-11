# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_universal_slice_selection.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_universal_slice_selection.s`
Purpose: verifies universal archive slice selection prefers the arm64e slice when linking an arm64e object. `_main` references `x` through pointer `p`, while helper archives provide `x=1` for arm64 and `x=0` for arm64e; the check confirms `x=0`. Integration role: archive/slice resolution, not relocation encoding.
