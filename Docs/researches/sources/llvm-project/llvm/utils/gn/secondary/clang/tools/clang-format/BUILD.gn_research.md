# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/tools/clang-format/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/tools/clang-format/BUILD.gn`
Builds the `clang-format` executable. The key design note is `assert_no_deps` forbidding AST/frontend/Sema/IR/MC layers, enforcing the tool’s lightweight architecture. Study it as an intentionally isolated consumer of formatting and replacement libraries.
