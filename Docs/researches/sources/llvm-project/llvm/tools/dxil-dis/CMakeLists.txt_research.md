# Research: sources/llvm-project/llvm/tools/dxil-dis/CMakeLists.txt

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/dxil-dis/CMakeLists.txt`
- Purpose: optional CMake logic to provide a `dxil-dis` tool target for tests, either from an existing `DXIL_DIS` executable or by building Microsoft’s DirectXShaderCompiler `llvm-dis`.
- Important configuration: `LLVM_INCLUDE_DXIL_TESTS`, `LLVM_TARGETS_TO_BUILD` must include `DirectX`, `DXIL_DIS`, optional `DXC_SOURCE_DIR`, `ExternalProject_Add(DXC)`.
- Dependencies: CMake `ExternalProject`, host symlink/copy behavior, remote GitHub repo when no local DXC source is provided.
- Integration role: test/tooling support only; it does not build as part of normal LLVM tool flow unless DXIL tests are enabled.
- Risks: pulls `main` from an external Git repo by default, so builds are non-hermetic unless `DXC_SOURCE_DIR`/`DXIL_DIS` is supplied; hard failure if DirectX target is absent.
- Study notes: target output is always exposed as `${LLVM_RUNTIME_OUTPUT_INTDIR}/dxil-dis${CMAKE_EXECUTABLE_SUFFIX}` for downstream test use.
