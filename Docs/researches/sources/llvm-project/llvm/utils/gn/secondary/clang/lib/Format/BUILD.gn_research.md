# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/lib/Format/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/lib/Format/BUILD.gn`
Builds `clangFormat`. The source list covers tokenization, annotators, line formatting, import sorting, namespace comments, numeric fixes, and qualifier alignment; deps stay intentionally below AST/frontend-heavy layers. This is a core standalone formatting engine; risk is behavior spread across many token-phase passes.
