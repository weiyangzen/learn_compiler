# Research: sources/llvm-project/llvm/tools/llvm-config/CMakeLists.txt

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-config/CMakeLists.txt`
- Purpose: builds `llvm-config` and computes the build/install metadata that the tool reports.
- Important symbols/configuration: disables `LLVM_LINK_LLVM_DYLIB` for this tool, computes `SYSTEM_LIBS`, extracts only LLVM-controlled ABI-relevant flags (`-stdlib=`, `-std=` plus EH/RTTI toggles), and generates `BuildVariables.inc`.
- Dependencies: uses LLVM CMake helpers such as `llvm_canonicalize_cmake_booleans`, `llvm_expand_pseudo_components`, and `build_native_tool`.
- Integration role: attaches `BuildVariables.inc` as an object dependency of `llvm-config.cpp`; handles cross-compiling by ensuring a native `llvm-config` exists when needed.
- Risks and study notes: comments show a deliberate policy of not echoing arbitrary user flags, only LLVM build-system flags that affect ABI/API; platform-specific system library formatting is prepared here, not in the runtime tool.
