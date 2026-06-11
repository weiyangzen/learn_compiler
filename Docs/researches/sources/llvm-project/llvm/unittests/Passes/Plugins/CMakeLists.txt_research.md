# Research: sources/llvm-project/llvm/unittests/Passes/Plugins/CMakeLists.txt

Source group: `group-007253-853c72b2e067`
Grouped report: `Docs/researches/groups/group-007253-853c72b2e067_research.md`

## `sources/llvm-project/llvm/unittests/Passes/Plugins/CMakeLists.txt`
Purpose: conditionally builds plugin-related unit tests and companion test plugins.
Important configuration: skipped on Windows/Cygwin because plugins intentionally rely on unresolved symbols from the host process; `PluginsTests` exports symbols and links `Support`, `Passes`, `Plugins`, `Core`, `AsmParser`.
Dependencies: plugin-capable host linking model, `LLVMTestingSupport`.
Integration role: build glue for dynamic pass-plugin loading tests.
Risks: platform gating means this coverage is absent on DLL-oriented environments.
Study notes: the comment captures the ABI assumption under test: plugin shared objects are not self-contained.
