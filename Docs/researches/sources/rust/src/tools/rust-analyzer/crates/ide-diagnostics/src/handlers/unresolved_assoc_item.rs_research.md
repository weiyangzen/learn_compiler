# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unresolved_assoc_item.rs

## Purpose
This handler reports associated item paths that do not resolve to any item on the target type or trait context.

## Important APIs/data structures
It consumes `hir::UnresolvedAssocItem`, reports at `d.expr_or_pat`, and emits rustc hard error `E0599` with message `no such associated item`.

## Control flow
The handler directly constructs the diagnostic and does not attach fixes.

## Dependencies
Associated item lookup and trait context checks are upstream in HIR. This file only depends on crate diagnostic types.

## Integration points
It shares rustc code `E0599` with unresolved method cases but has a narrower message for associated item paths.

## Risks
No fix is provided. The diagnostic must avoid false positives for dyn supertrait associated types and other projection-heavy cases, which are covered by tests.

## Test/build signals
Tests cover bare missing associated items, missing trait-associated constants on an unimplemented type, and a dyn supertrait associated-type case that should not report.
