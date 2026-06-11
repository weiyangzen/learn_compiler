# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-reorder-fields/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-reorder-fields/BUILD.gn`
Builds `clangReorderFields`, a library for field-layout refactoring. Dependencies on `Index`, `Lex`, and `Tooling/Core` suggest it needs both AST structure and source-edit precision. Risk is semantic correctness around designated initializers and serialized AST references.
