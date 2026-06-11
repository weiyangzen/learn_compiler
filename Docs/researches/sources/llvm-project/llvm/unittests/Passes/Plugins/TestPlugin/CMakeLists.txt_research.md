# Research: sources/llvm-project/llvm/unittests/Passes/Plugins/TestPlugin/CMakeLists.txt

Source group: `group-007253-853c72b2e067`
Grouped report: `Docs/researches/groups/group-007253-853c72b2e067_research.md`

## `sources/llvm-project/llvm/unittests/Passes/Plugins/TestPlugin/CMakeLists.txt`
Purpose: builds `TestPlugin` module and colocates it with `PluginsTests`.
Important configuration: same pattern as `DoublerPlugin`: module library, custom output directory, `intrinsics_gen`, dependency edge from `PluginsTests`.
Dependencies: build-tree plugin discovery.
Integration role: guarantees the primary plugin fixture is built before runtime-loading tests.
Risks: same output-path fragility as the sibling plugin target.
Study notes: symmetric build recipe makes plugin tests easier to reason about.
