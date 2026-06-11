# Research: sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/Plugin/CMakeLists.txt

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/Plugin/CMakeLists.txt`
- Purpose: builds the `CGTestPlugin` shared module on supported platforms.
- Important symbols/configuration: guarded out on Windows/Cygwin, uses `add_llvm_library(... MODULE BUILDTREE_ONLY ...)`, depends on generated intrinsics/tablegen outputs.
- Dependencies: plugin source files `CodeGenTestPass.cpp` and `Plugin.cpp`.
- Integration role: produces the dynamically loaded codegen plugin used by `PluginTest.cpp`.
- Risks: platform guard means plugin tests are effectively non-portable from this CMake definition alone.
- Study notes: `add_dependencies(CGPluginTest CGTestPlugin)` ensures the test executable is built after the plugin module.
