# Research: sources/llvm-project/llvm/unittests/Passes/Plugins/DoublerPlugin/DoublerPlugin.cpp

Source group: `group-007253-853c72b2e067`
Grouped report: `Docs/researches/groups/group-007253-853c72b2e067_research.md`

## `sources/llvm-project/llvm/unittests/Passes/Plugins/DoublerPlugin/DoublerPlugin.cpp`
Purpose: defines a loadable pass plugin whose module pass doubles the initializer of global `@doubleme`.
Important symbols: `DoublerModulePass`, `registerPipelineParsingCallback`, pipeline token `doubler-pass`, exported `llvmGetPassPluginInfo`.
Dependencies: `Module`, `PassBuilder`, `PassPlugin`.
Integration role: functional plugin used by `PluginsTest.cpp` to verify repeated plugin loading and callback registration.
Risks: assumes a `GlobalVariable` named `doubleme` with a valid initializer exists; bad IR would crash via `cast`.
Study notes: good minimal example of a new-pass-manager module plugin with visible state mutation.
