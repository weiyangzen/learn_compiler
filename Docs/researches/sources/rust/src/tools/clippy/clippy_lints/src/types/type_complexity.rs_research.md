# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/type_complexity.rs

## Purpose
This helper scores HIR types for structural complexity and emits `TYPE_COMPLEXITY` when a configured threshold is exceeded.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, ty, type_complexity_threshold) -> bool`. `TypeComplexityVisitor` stores `score` and current `nest` while visiting type nodes.

## Control Flow
The helper visits the type with `visit_ty_unambig`, accumulating score. Pointers and references add small cost, paths/slices/tuples/arrays add nesting-scaled cost, Rust ABI function pointers add high cost, and trait objects add cost based on lifetime-bound complexity. If the final score exceeds the threshold, it emits a lint.

## Dependencies
It depends on rustc HIR type visitors, `ExternAbi`, generic parameter kind inspection, and the parent `TYPE_COMPLEXITY` lint.

## Integration Points
`types/mod.rs` calls this before other type helper checks for top-level type visits, but suppresses it for nested recursive calls to avoid duplicate/noisy diagnostics.

## Risks
The score is heuristic and may not match human readability in all cases. Threshold changes can have broad diagnostic impact.

## Test/Build Signals
Tests should cover nested generics, trait objects with and without lifetime parameters, function pointers, inferred types, and threshold configuration. Build risk comes from visitor trait or HIR type-kind changes.
