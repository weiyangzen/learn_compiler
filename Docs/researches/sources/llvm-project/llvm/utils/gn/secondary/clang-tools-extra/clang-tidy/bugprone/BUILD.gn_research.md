# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/bugprone/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/bugprone/BUILD.gn`
Builds the very large `clangTidyBugproneModule`. Dependencies include flow-sensitive analysis models plus `cppcoreguidelines`, reflecting heavy semantic analysis; the source list spans correctness, UB, ownership, macros, arithmetic, APIs, and control flow. Integration role is one of the broadest tidy modules; risk is registration complexity and high cross-module overlap.
