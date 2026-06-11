# Research: sources/llvm-project/llvm/lib/Target/Xtensa/TargetInfo/CMakeLists.txt

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/TargetInfo/CMakeLists.txt`
Build wiring for the minimal Xtensa target-info library. It compiles `XtensaTargetInfo.cpp`, links `MC` and `Support`, and adds the result to the `Xtensa` component. Study note: this is the first layer registered during target initialization, before full MC/codegen support.
