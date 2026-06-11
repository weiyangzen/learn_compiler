# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-mca/X86/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-mca/X86/BUILD.gn`
Defines test-only `source_set("X86")` instead of a library so all test `.cpp` files are loaded. It depends on `Target/X86`, `gtest`, and internal `MCTargetDesc`, with private include dirs. Risk/study: source-set choice is deliberate to preserve test registration behavior.
