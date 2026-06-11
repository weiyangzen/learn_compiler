# Research: sources/llvm-project/llvm/tools/spirv-tools/CMakeLists.txt

Source group: `group-007220-eb3ae5e955df`
Grouped report: `Docs/researches/groups/group-007220-eb3ae5e955df_research.md`

## `sources/llvm-project/llvm/tools/spirv-tools/CMakeLists.txt`
- Purpose: optional build glue for SPIRV-Tools binaries used by LLVM tests.
- Configuration: gated by `LLVM_INCLUDE_SPIRV_TOOLS_TESTS`; if disabled, the directory returns immediately. When enabled, callers may provide `SPIRV_DIS`, `SPIRV_VAL`, `SPIRV_AS`, `SPIRV_LINK` paths, otherwise CMake fetches and builds SPIRV-Tools from GitHub `main`.
- Dependencies/integration: uses `ExternalProject_Add` to clone `https://github.com/KhronosGroup/SPIRV-Tools.git`, run `utils/git-sync-deps`, and build `spirv-dis`, `spirv-val`, `spirv-as`, `spirv-link`; then exposes custom targets that symlink or copy those binaries into `LLVM_RUNTIME_OUTPUT_INTDIR`.
- Platform behavior: uses `create_symlink` on Unix hosts and `copy` elsewhere.
- Risks: pinned to upstream `main`, so builds are not reproducible; custom `DOWNLOAD_COMMAND`/`UPDATE_COMMAND` shell chaining assumes `git` and Python are available; only test enablement drives this path, so failures may appear only in test-oriented configurations.
- Study notes: this file is pure test-tool provisioning, not compiler/runtime logic.
