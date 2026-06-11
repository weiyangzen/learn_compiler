# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Target/AArch64/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Target/AArch64/BUILD.gn`
Defines `AArch64Tests` with codegen, GlobalISel, MIR parser, SelectionDAG, target desc/info/utils, and internal `AArch64GenSDNodeInfo`; it also includes AArch64 private headers. Role is target-internal AArch64 testing. Risk/study: private include reach-ins and generated-target deps are brittle.
