# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptStmt.h

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptStmt.h`
- Defines the full RC AST and supporting value types: `RCInt`, `IntWithNotMask`, `IntOrString`, resource classes, optional statements, menu/dialog/version-info helpers, and the visitor-facing base types.
- `RCInt` preserves both numeric value and whether the literal carried an `L` suffix; arithmetic operators propagate the `Long` bit with OR semantics.
- `IntWithNotMask` models RC’s unusual `not` behavior: arithmetic updates both value and an exclusion mask, which is especially relevant for style expressions.
- `IntOrString` is a compact tagged union used throughout names/types/contents; it supports either numeric IDs or textual identifiers/strings.
- `RCResource` is the common base with `ResName`, `MemoryFlags`, visitor hooks, default flags, and resource-kind/type queries. `OptStatementsRCResource` factors shared handling for resources that carry an `OptionalStmtList`.
- The concrete resource classes expose the parser’s schema directly: accelerators, file resources (`BitmapResource`, `CursorResource`, `IconResource`, `HTMLResource`), recursive menus, string tables, dialogs/controls, user-defined resources, and `VersionInfoResource` with nested `VersionInfoBlock`/`VersionInfoValue`.
- Integration role: this is the in-memory ABI between parsing and emission/inspection. `ResourceVisitor` consumers depend on these exact classes and fields.
- Risks/study notes: many classes store `StringRef`, so AST lifetime is tied to token/input storage. `RCInt` and `IntWithNotMask` arithmetic has no explicit divide-by-zero checks. `CursorResource`/`IconResource` lack `getResourceType()` overrides in visible code, so consumers must use `getKind()`/type name unless another layer special-cases them.
