# Research: sources/rust-clippy/clippy_lints/src/types/type_complexity.rs

## Purpose
Implements `TYPE_COMPLEXITY`, scoring type syntax and warning when it exceeds the configured threshold.

## Important APIs/Data Structures
`check` computes a score with `TypeComplexityVisitor`, which tracks cumulative score and nesting depth.

## Control Flow
The visitor adds small cost for refs/pointers, nesting-scaled cost for paths/slices/tuples/arrays, high cost for Rust function pointers, and trait-object cost based on lifetime-bound complexity. `check` lints when the score exceeds the threshold.

## Dependencies
Uses rustc HIR type visitor APIs, `ExternAbi`, generic parameter inspection, and `span_lint`.

## Integration Points
Called first by `types/mod.rs` on non-nested type checks so a top-level complexity warning suppresses other type lints for that type.

## Risks
The heuristic is intentionally approximate and can be sensitive to threshold tuning, nested aliases, and syntax rather than semantic complexity.

## Test/Build Signals
Tests should cover nested generics, function pointers, trait objects with/without lifetime parameters, inferred types, and threshold boundary values from config.
