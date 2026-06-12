# Research: sources/rust-bindgen/bindgen/ir/item_kind.rs

## Purpose
`item_kind.rs` defines the sum type for the four categories of IR items bindgen parses: modules, types, functions, and variables. It provides typed accessors and DOT attribute dispatch.

## Important APIs/data structures
- `ItemKind::Module(Module)`, `Type(Type)`, `Function(Function)`, and `Var(Var)`.
- Accessors include `as_module`, `as_function`, `expect_function`, `as_type`, `as_type_mut`, `expect_type`, `as_var`, and boolean checks.
- `kind_name` returns a stable string label used in diagnostics/DOT output.
- `DotAttributes for ItemKind` writes the kind row and dispatches to the contained IR node.

## Control flow
- `Item` stores exactly one `ItemKind`.
- Parsing constructs `ItemKind` values after specific parser success.
- Consumers pattern-match or use accessors to enforce expected kinds.
- DOT output flows from `Item` to `ItemKind` and then to the inner module/type/function/var.

## Dependencies
This file depends on `BindgenContext`, `DotAttributes`, `Function`, `Module`, `Type`, `Var`, and I/O.

## Integration points
- `context.rs` uses kind predicates for checked ID conversions and insertion validation.
- `item.rs` uses kind accessors for parsing, naming, tracing, top-level checks, and codegen enablement.
- Analysis and codegen modules branch on `ItemKind` to handle each item category.

## Risks
- `expect_*` methods panic on mismatched kinds; callers must use checked IDs or prior predicates.
- Adding a new item kind would require updates across parsing, tracing, codegen enablement, DOT output, and analyses.
- `as_type_mut` enables mutation of type internals; context code must preserve graph invariants when using it.

## Test/build signals
- There are no local tests.
- Compile errors are the primary signal when a variant or accessor contract changes.
- Runtime panics from `expect_*` indicate broken typed-ID or parser invariants.
