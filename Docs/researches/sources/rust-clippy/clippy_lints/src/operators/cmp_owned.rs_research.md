# Research: sources/rust-clippy/clippy_lints/src/operators/cmp_owned.rs

## Purpose
Finds comparisons that allocate or create owned values solely for equality or ordering checks, such as `to_string`, `to_owned`, `String::from`, or non-copy `From::from`.

## Important APIs/Data Structures
The entry point is `check`. `EqImpl` records whether `PartialEq` is implemented in either direction. `symmetric_partial_eq` queries the language `eq_trait`.

## Control Flow
For comparison operators, `check` inspects both operands. `check_op` recognizes owned-conversion calls, compares the converted argument type against the other operand with and without deref, and emits a suggestion when a direct comparison is available.

## Dependencies
Depends on `MaybeQPath`, `implements_trait`, `is_copy`, `snippet_with_context`, Rust HIR expression kinds, and `LateContext` type-dependent method resolution.

## Integration Points
Called by `operators/mod.rs` after other binary-operator checks. Its diagnostics use the `CMP_OWNED` lint declared by the operator module.

## Risks
Trait-direction handling is subtle. Suggestions can be wrong if a user intentionally relies on allocation side effects or unusual `PartialEq` implementations, so spans and implementation direction must remain precise.

## Test/Build Signals
Tests should include method calls, associated `from` calls, dereferenced operands, asymmetric `PartialEq`, copy and non-copy conversions, and macro hygiene contexts.
