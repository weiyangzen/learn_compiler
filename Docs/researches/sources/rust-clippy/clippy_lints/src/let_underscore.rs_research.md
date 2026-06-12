# Research: sources/rust-clippy/clippy_lints/src/let_underscore.rs

## Purpose
`let_underscore.rs` implements `LET_UNDERSCORE_FUTURE`, `LET_UNDERSCORE_LOCK`, `LET_UNDERSCORE_MUST_USE`, and `LET_UNDERSCORE_UNTYPED`. It warns about `let _ = expr` patterns that immediately discard important values or hide type changes.

## Important APIs/data structures
The stateless `LetUnderscore` pass checks HIR `LetStmt` nodes with wildcard patterns. It uses type walking for parking_lot guard types, `Future` trait implementation checks, must-use type/function helpers, suggestability checks, and span construction after the wildcard.

## Control flow
`check_local` only handles normal locals with `PatKind::Wild`, an initializer, and non-external-macro span. It prioritizes diagnostics for synchronization guards, futures, must-use types, and must-use function results. Independently, if the pattern uses default binding modes and has no type annotation, it emits `LET_UNDERSCORE_UNTYPED` unless the initializer type is unnameable or proc-macro-generated, with help pointing where a type annotation could be inserted.

## Dependencies
The lint depends on HIR let metadata, type checking, trait checks, parking_lot path matching, must-use helpers, proc-macro detection, and diagnostic helpers.

## Integration points
`lib.rs` registers `LetUnderscore` as a late pass. It overlaps intentionally with rustc's lock lint for standard locks while covering parking_lot guards and broader restriction checks.

## Risks
The pass can emit both a semantic discard lint and the untyped restriction lint for one local. Guard detection depends on path lists. Suggestability filtering prevents impossible type annotations but may suppress useful warnings.

## Test/build signals
Tests should cover futures, parking_lot locks, must-use types and functions, typed and untyped wildcards, `_ = expr` without `let`, unnameable types, proc macros, and external macros. Build risks include HIR `LetStmt` fields and type-walk APIs.
