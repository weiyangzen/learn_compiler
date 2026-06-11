# Research: sources/llvm-project/llvm/tools/verify-uselistorder/CMakeLists.txt

Source group: `group-007220-eb3ae5e955df`
Grouped report: `Docs/researches/groups/group-007220-eb3ae5e955df_research.md`

## `sources/llvm-project/llvm/tools/verify-uselistorder/CMakeLists.txt`
- Purpose: defines the `verify-uselistorder` tool target.
- Configuration: links IR parsing/serialization components `AsmParser`, `BitReader`, `BitWriter`, `Core`, `IRReader`, `Support`; builds from `verify-uselistorder.cpp`; depends on `intrinsics_gen`.
- Integration role: registers a developer/debugging utility for round-tripping LLVM IR/bitcode while preserving use-list ordering.
- Study note: the component list explains the implementation split in the `.cpp`: it needs both textual IR and bitcode read/write paths.
