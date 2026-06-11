# Research: sources/llvm-project/llvm/unittests/Passes/Plugins/DoublerPlugin/CMakeLists.txt

Source group: `group-007253-853c72b2e067`
Grouped report: `Docs/researches/groups/group-007253-853c72b2e067_research.md`

## `sources/llvm-project/llvm/unittests/Passes/Plugins/DoublerPlugin/CMakeLists.txt`
Purpose: builds the `DoublerPlugin` test plugin module and places it next to the test executable.
Important configuration: `add_llvm_library(... MODULE BUILDTREE_ONLY ...)`, custom output directories, dependencies on `intrinsics_gen` and `PluginsTests`.
Dependencies: build-tree plugin loading via predictable relative paths.
Integration role: ensures the plugin binary exists where `PluginsTest.cpp` expects it.
Risks: path assumptions are fragile if output-directory conventions change.
Study notes: mirrors the `TestPlugin` build recipe, differing only in source and target name.
