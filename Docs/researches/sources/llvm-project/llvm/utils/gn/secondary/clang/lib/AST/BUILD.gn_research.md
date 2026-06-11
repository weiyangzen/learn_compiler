# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/lib/AST/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/lib/AST/BUILD.gn`
Builds `clangAST`, one of Clang’s largest core libraries, and also generates local `Opcodes` and `AttrDocTable`. The source list spans AST nodes, comments, mangling, bytecode interpreter, ODR hashing, constant evaluation, layouts, and printers; public/private deps carefully distinguish generated headers used in public APIs. Risk is extreme build fan-out and dependence on many generated `.inc` contracts.
