# Research: sources/rust-bindgen/bindgen/ir/module.rs

## Purpose
`module.rs` models C++ namespaces as IR modules, including inline namespace state and child item membership. It also parses namespace cursors and recurses into their contents under the corresponding module scope.

## Important APIs/data structures
- `ModuleKind` distinguishes `Normal` and `Inline` namespaces.
- `Module` stores optional name, kind, and `children: ItemSet`.
- Accessors expose `name`, mutable/immutable children, and `is_inline`.
- `DotAttributes for Module` writes module kind.
- `ClangSubItemParser for Module` recognizes `CXCursor_Namespace`.

## Control flow
- `Module::parse` asks `BindgenContext::module` for an existing or new module ID for the namespace cursor.
- It then calls `ctx.with_module(module_id, ...)` and visits sorted child cursors, passing each to `parse_one` with the module parent ID.
- The parser returns `ParseResult::AlreadyResolved` because the context creates and owns the module item.

## Dependencies
This file depends on `BindgenContext`, `DotAttributes`, `ItemSet`, Clang wrappers, parse traits/result types, `parse_one`, and I/O.

## Integration points
- `context.rs` constructs root and namespace module items, tracks current module, and maintains module children.
- `item.rs` uses modules for naming, namespace paths, top-level detection, and codegen depth.
- `dot.rs` emits dotted module-child edges from `Module::children`.
- Allowlist/codegen traversal treats modules specially so containment does not automatically make all children allowlisted.

## Risks
- Inline namespace behavior depends on options in naming logic outside this file; `ModuleKind` must be preserved accurately.
- Child membership is convenience data but also supports codegen reachability and diagnostics; missing children can drop items from generated output.
- Anonymous namespace names are `None`, so naming consumers must synthesize stable names.

## Test/build signals
- There are no local tests.
- Generated bindings for nested namespaces, inline namespaces, anonymous namespaces, and module DOT graphs are the practical validation signals.
