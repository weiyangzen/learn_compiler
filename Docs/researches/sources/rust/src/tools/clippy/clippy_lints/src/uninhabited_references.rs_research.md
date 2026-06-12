# Research: sources/rust/src/tools/clippy/clippy_lints/src/uninhabited_references.rs

## Purpose
This lint detects references to uninhabited types in places where safe code could create or expose impossible values, specifically dereferencing such references and returning them from functions.

## Important APIs/Data Structures
The pass is `UninhabitedReferences`, declaring `UNINHABITED_REFERENCES`. It uses `check_expr` for dereferences and `check_fn` for function return types.

## Control Flow
`check_expr` skips external macros, then lints unary dereference expressions whose adjusted expression type is privately uninhabited. `check_fn` skips closures and external macros, then inspects explicit return types; if a return type is a reference to a lowered uninhabited type, it emits a diagnostic.

## Dependencies
It depends on HIR expression/function types, `lower_ty`, rustc type inhabitedness via `is_privately_uninhabited`, and Clippy diagnostics.

## Integration Points
This standalone `LateLintPass` complements unsafe-code lints by identifying safe-code operations that become UB if unsafe code produced such references.

## Risks
The lint relies on rustc inhabitedness and privacy-sensitive type queries. It only handles explicit reference return types and direct dereferences, not all ways uninhabited references can be propagated.

## Test/Build Signals
Tests should cover `!`, empty enums, `Infallible`, dereference expressions, function returns, closures skipped, macro spans, and private uninhabited types. Build risk comes from inhabitedness and HIR return type APIs.
