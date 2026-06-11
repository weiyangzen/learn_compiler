# Research: sources/llvm-project/llvm/tools/llvm-offload-wrapper/CMakeLists.txt

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-offload-wrapper/CMakeLists.txt`
- Build recipe for `llvm-offload-wrapper`.
- Links IR and offloading support layers: `BitWriter`, `Core`, `FrontendOffloading`, `Object`, `Option`, `Support`, `TargetParser`.
- `intrinsics_gen` dependency is required for LLVM IR/module emission infrastructure.
- Integration note: unlike `llvm-offload-binary`, this tool generates LLVM bitcode wrappers, so it needs `Core`/`BitWriter` rather than archive utilities.
