# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceVisitor.h

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceVisitor.h`
- Declares the visitor interface used by parsed RC resources and optional statements.
- The API is resource-centric: one pure virtual method per top-level resource kind plus one per optional statement kind (`CaptionStmt`, `LanguageResource`, `MenuStmt`, etc.).
- Integration role: downstream passes such as resource-file writing can operate on the AST without embedding parsing logic; AST nodes in `ResourceScriptStmt.h` dispatch into this interface via `visit()`.
- Design note: methods take concrete node pointers for statements but `const RCResource *` for most resource kinds, so type refinement is encoded by which method was called rather than by parameter type.
- Risk: adding a new resource/statement kind requires synchronized updates in the AST classes and all visitor implementations.
