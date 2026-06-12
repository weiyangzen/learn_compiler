# Research: sources/rust-clippy/clippy_utils/src/comparisons.rs

## Purpose

`comparisons.rs` normalizes binary comparison operators so lints can reason about relational expressions in a single orientation.

## Important APIs/Data Structures

- `Rel` represents normalized relations: `Lt`, `Le`, `Eq`, and `Ne`.
- `normalize_comparison` converts a `BinOpKind` with left and right expressions into `(Rel, lhs, rhs)`.

## Control Flow

Less-than and less-or-equal keep operand order. Greater-than and greater-or-equal swap operands and map to `Lt` or `Le`. Equality and inequality map to `Eq` or `Ne`; equality currently returns operands in reversed order, which callers must treat as symmetric.

## Dependencies

The module depends only on `rustc_hir::{BinOpKind, Expr}`.

## Integration Points

Clippy lints use this helper to avoid duplicating operator normalization logic when detecting comparison patterns.

## Risks

Only comparison operators are handled; all others return `None`. Callers that care about preserving source-side operand roles must account for swapped or symmetric ordering.

## Test/Build Signals

Unit-style tests should assert normalization for `<`, `<=`, `>`, `>=`, `==`, `!=`, and `None` for arithmetic/logical operators.
