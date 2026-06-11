# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/include/clang/AST/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/include/clang/AST/BUILD.gn`
Defines many `clang_tablegen` rules for AST-generated headers: attrs, stmt/decl/type nodes, readers/writers, comments, HTML tags, and data collectors. This file is pure codegen plumbing for public/private AST headers. Risk is generated-header dependency mistakes propagating widely into the Clang build.
