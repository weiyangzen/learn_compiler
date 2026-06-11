# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CodeGen/CGPluginTest/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CodeGen/CGPluginTest/BUILD.gn`
Builds `CGPluginTest` against its plugin plus IR/MC/Target support, and exports symbols with `-rdynamic` on ELF-like hosts. Role is codegen plugin loading coverage. Risk/study: plugin infrastructure, not codegen semantics, is the fragile part.
