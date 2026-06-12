# Research: sources/rust-clippy/clippy_lints/src/multiple_bound_locations.rs

## Purpose
Implements `MULTIPLE_BOUND_LOCATIONS`, a style lint warning when a generic parameter has bounds both inline in the parameter list and in the `where` clause.

## Important APIs/Data Structures
`MultipleBoundLocations` is an early pass. It stores inline-bounded generic names and spans in an `FxHashMap`, then compares them with `WherePredicateKind::BoundPredicate` and `RegionPredicate` entries.

## Control Flow
`check_fn` filters to function items with both generic parameters and where predicates. It records generic parameters whose inline bounds are non-empty. It then scans where predicates; when the bounded type or lifetime source text matches a recorded generic name and has bounds, it emits a multi-span lint over both locations.

## Dependencies
The lint uses rustc AST function/generic/where-clause structures, `SpanRangeExt` for source-text matching, and `span_lint`.

## Integration Points
It is registered through `declare_lint_pass!` and runs as an early lint because the source placement of bounds is syntactic.

## Risks
Source-text matching for bounded types is conservative and can miss complex type paths or formatted generics. It focuses on functions, not every possible generic item kind.

## Test/Build Signals
Tests should include type parameter bounds, lifetime bounds, where-clause bounds, no inline bounds, complex bounded types, empty bounds, and formatting/macro cases.
