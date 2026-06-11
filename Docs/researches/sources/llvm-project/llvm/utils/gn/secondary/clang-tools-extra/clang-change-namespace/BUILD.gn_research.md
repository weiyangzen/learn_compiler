# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-change-namespace/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-change-namespace/BUILD.gn`
Builds `clangChangeNamespace`, a library for namespace-moving refactors. Deps include AST matchers, format, frontend, lex, serialization, and tooling, indicating source-to-source transformation with AST-driven matching. Risk is high semantic sensitivity to serialized AST and formatting changes.
