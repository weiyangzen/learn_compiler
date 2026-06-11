# Research: sources/llvm-project/llvm/tools/llvm-offload-binary/CMakeLists.txt

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-offload-binary/CMakeLists.txt`
- Build recipe for the `llvm-offload-binary` tool.
- Links only `BinaryFormat`, `Object`, and `Support`, matching the tool’s scope: packaging/extracting offload images rather than codegen.
- `add_llvm_tool_symlink(clang-offload-packager llvm-offload-binary)` preserves a legacy executable name.
- Dependency on `intrinsics_gen` is build-system standard LLVM tooling glue.
- Study note: the symlink plus source warning in the `.cpp` shows an active rename path from `clang-offload-packager` to `llvm-offload-binary`.
