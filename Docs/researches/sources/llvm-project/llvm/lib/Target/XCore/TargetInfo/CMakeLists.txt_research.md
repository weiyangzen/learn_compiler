# Research: sources/llvm-project/llvm/lib/Target/XCore/TargetInfo/CMakeLists.txt

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/TargetInfo/CMakeLists.txt`
Builds the `LLVMXCoreInfo` target-info library from `XCoreTargetInfo.cpp`.

Dependencies are only `MC` and `Support`, reflecting its narrow job of target registration. Integration role: this is the lowest-level XCore component consumed by MC and codegen layers.
