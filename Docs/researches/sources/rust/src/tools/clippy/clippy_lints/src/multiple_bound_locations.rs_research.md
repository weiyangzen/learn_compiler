# Research: sources/rust/src/tools/clippy/clippy_lints/src/multiple_bound_locations.rs

## Purpose
Implements `MULTIPLE_BOUND_LOCATIONS`, warning when a generic parameter has bounds both inline and in a `where` clause.

## Important APIs/Data Structures
`MultipleBoundLocations` is an early pass. It builds an `FxHashMap` from generic parameter names with inline bounds to their spans, then compares against `WherePredicateKind::BoundPredicate` and `RegionPredicate`.

## Control Flow
`check_fn` filters to functions with both generic params and where predicates. It records inline bounds from params, then walks where predicates. If the bounded type or lifetime text matches a recorded generic parameter and has bounds, it calls `emit_lint` with both spans.

## Dependencies
Uses rustc AST function/generic structures, `FnKind`, `WherePredicateKind`, source-text access through `SpanRangeExt`, `FxHashMap`, and diagnostics.

## Integration Points
Registered by `declare_lint_pass!` as an early lint pass over function declarations.

## Risks
Matching type predicates by source text is simple and may miss complex forms or formatting cases. The lint currently checks functions only, not every generic item form.

## Test/Build Signals
Tests should cover type params, lifetime params, inline-only bounds, where-only bounds, both locations, empty where predicates, bound generic params, associated type equality predicates, and formatted or macro-generated bounds.
