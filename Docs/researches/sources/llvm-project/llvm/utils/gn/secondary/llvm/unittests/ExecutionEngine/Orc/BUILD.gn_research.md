# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/ExecutionEngine/Orc/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/ExecutionEngine/Orc/BUILD.gn`
Defines `OrcJITTests` with broad Orc, RuntimeDyld, Object, IR, `NativeTarget`, and testing support; ELF-like hosts export symbols via `-rdynamic`. Role is the main Orc/JIT API and layer test binary. Risk/study: many subcomponents are co-located here, so link/load errors can mask logic failures.
