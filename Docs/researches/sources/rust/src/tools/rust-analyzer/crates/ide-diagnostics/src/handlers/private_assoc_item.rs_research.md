# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/private_assoc_item.rs

## Purpose
This handler reports references to associated functions, constants, or type aliases that are not visible from the current module.

## Important APIs/data structures
It consumes `hir::PrivateAssocItem`, examines `hir::AssocItem::{Function, Const, TypeAlias}`, formats names through HIR display APIs, and emits `DiagnosticCode::RustcHardError("E0624")`.

## Control flow
The handler builds a kind-specific message such as `function `method` is private`, points at `d.expr_or_pat`, and marks the diagnostic stable. A FIXME notes that no quick fix exists.

## Dependencies
The handler depends on HIR associated-item metadata and crate diagnostic construction. Visibility analysis is performed upstream.

## Integration points
It bridges HIR privacy diagnostics into rustc-compatible IDE diagnostics for method calls and associated-item paths.

## Risks
Because there is no quick fix, the user must decide whether to expose the item or change usage. Name lookup can be absent, in which case the message omits the item name.

## Test/build signals
Tests cover private methods, associated functions, associated constants, associated types, trait-associated methods, and local/visible cases that should not report.
