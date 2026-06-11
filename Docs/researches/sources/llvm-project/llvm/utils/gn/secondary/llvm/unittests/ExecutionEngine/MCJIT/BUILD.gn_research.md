# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/ExecutionEngine/MCJIT/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/ExecutionEngine/MCJIT/BUILD.gn`
Builds `MCJITTests` with analysis, ExecutionEngine/MCJIT/RuntimeDyld, IR/MC/pass/target libs, and `NativeTarget`; Windows adds `MCJITTests.def`. Role is MCJIT runtime testing. Risk/study: native-target requirement and platform `.def` handling make packaging/platform drift important.
