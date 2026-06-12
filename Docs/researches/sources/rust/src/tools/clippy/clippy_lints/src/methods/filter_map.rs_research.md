# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/filter_map.rs

## Purpose
Implements several lints for manual `filter_map`, `find_map`, and option/result filter-map chains built from filter/map/unwrap combinations.

## Important APIs/Data Structures
Important internals include `OffendingFilterExpr`, `CalledMethod`, `CheckResult`, `is_filter_some_map_unwrap`, `is_filter_ok_map_unwrap`, `is_find_or_filter`, and public check entry points used by the methods pass.

## Control Flow
It classifies chained `filter`, `find`, `map`, and `unwrap` calls, or closure bodies returning `Option`, determines the equivalent adapter, and emits structured suggestions with closure rewrites.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
