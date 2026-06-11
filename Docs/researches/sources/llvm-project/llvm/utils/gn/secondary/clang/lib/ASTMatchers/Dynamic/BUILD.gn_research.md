# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/lib/ASTMatchers/Dynamic/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/lib/ASTMatchers/Dynamic/BUILD.gn`
Builds `clangDynamicASTMatchers`. Sources cover diagnostics, marshalling, parsing, registry, and variant values, making matchers configurable at runtime. Risk is API/registry drift affecting tools like `clang-query` and query-based tidy checks.
