# Research: sources/llvm-project/llvm/lib/Target/LoongArch/TargetInfo/CMakeLists.txt

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/TargetInfo/CMakeLists.txt`
- Purpose: build rule for the `LLVMLoongArchInfo` component.
- Important configuration: compiles `LoongArchTargetInfo.cpp`; links `MC` and `Support`; adds to `LoongArch` component group.
- Integration role: target-info library is the minimal registration layer separate from MC/codegen.
- Study note: clean component split mirrors LLVM target structure: `TargetInfo` is intentionally lightweight.
