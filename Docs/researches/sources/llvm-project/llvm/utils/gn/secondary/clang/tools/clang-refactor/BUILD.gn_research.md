# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/tools/clang-refactor/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/tools/clang-refactor/BUILD.gn`
Builds `clang-refactor`, a CLI over refactoring libraries. Sources are only `ClangRefactor.cpp` and `TestSupport.cpp`, but deps bring in AST/format/frontend/lex/rewrite/tooling/refactoring. Study it as the front door to libTooling refactoring actions.
