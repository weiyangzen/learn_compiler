# Research: sources/llvm-project/llvm/lib/Target/M68k/TargetInfo/CMakeLists.txt

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/TargetInfo/CMakeLists.txt`
Build manifest for the lightweight `LLVMM68kInfo` component. It only compiles `M68kTargetInfo.cpp` and links `MC` and `Support`, reflecting LLVM’s split between target registration info and the heavier codegen/MC-desc libraries. Useful orientation: this is the earliest registration layer.
