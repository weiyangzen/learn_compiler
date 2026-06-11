# Research: sources/llvm-project/llvm/tools/llvm-split/CMakeLists.txt

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-split/CMakeLists.txt`
- Build config for `llvm-split`, linking IR reading, bitcode writing, codegen/target components, and IPO/transform utilities, with `intrinsics_gen` dependency.
- Integration note: the larger link set is needed because the tool can optionally drive `TargetMachine::splitModule`, not just generic `SplitModule`.
