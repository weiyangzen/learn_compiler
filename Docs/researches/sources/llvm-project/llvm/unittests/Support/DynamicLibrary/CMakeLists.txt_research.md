# Research: sources/llvm-project/llvm/unittests/Support/DynamicLibrary/CMakeLists.txt

Source group: `group-007257-9f79d890e3c4`
Grouped report: `Docs/researches/groups/group-007257-9f79d890e3c4_research.md`

## `sources/llvm-project/llvm/unittests/Support/DynamicLibrary/CMakeLists.txt`
- Purpose: builds the dynamic-library test matrix: one static support lib, one unittest executable, and two loadable modules (`PipSqueak`, `SecondLib`).
- Important configuration: `DynamicLibraryLib` contains `ExportedFuncs.cpp`; `DynamicLibraryTests` may use `EXPORT_SYMBOLS` except on AIX; `dynlib_add_module()` builds `MODULE` targets with empty prefix and `LLVM_PLUGIN_EXT` suffix; Linux explicitly removes `-Wl,-z,nodelete` because unload behavior is under test.
- Dependencies/integration: links Support, optionally forces allocator linkage under `LLVM_INTEGRATED_CRT_ALLOC`, and arranges output directories so symbol-extraction logic sees all artifacts together.
- Risks/study notes: this setup is platform-sensitive by design; symbol export, unloadability, and allocator interposition are all build-system behaviors being tested as much as runtime APIs.
