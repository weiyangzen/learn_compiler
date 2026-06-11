# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/custom/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/custom/BUILD.gn`
Builds the `clangTidyCustomModule`. It depends on `clang-query`, implying query-driven or user-defined checks, and only exposes `CustomTidyModule.cpp` plus `QueryCheck.cpp`. Integration role is extensibility rather than a fixed ruleset; risk is feature behavior hinging on query language stability.
