# Research: sources/llvm-project/llvm/lib/Target/NVPTX/TargetInfo/CMakeLists.txt

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMNVPTXInfo` component from `NVPTXTargetInfo.cpp`.
- Important configuration: links only `MC` and `Support`, and adds the library to the `NVPTX` component group.
- Integration: this is the lightweight target-registration layer used before the full codegen stack is pulled in.
- Study notes: keeping `TargetInfo` separate from codegen matches LLVM’s standard target decomposition and reduces dependency surface for tools that only need target discovery.
