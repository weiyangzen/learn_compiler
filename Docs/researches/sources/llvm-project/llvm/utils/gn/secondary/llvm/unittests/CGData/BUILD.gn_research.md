# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CGData/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CGData/BUILD.gn`
Builds `CodeGenDataTests` with `CGData`, `CodeGen`, IR/MC/Target/Testing support, and `TargetsToBuild`. Integration role is testing codegen-profile/data structures that need target context. Risk/study: target registration is required even though tests appear data-structure-centric.
