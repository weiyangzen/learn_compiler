# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_filter.rs

## Purpose
Implements the method lint logic for iterator `.filter()` calls that keep only `Option::is_some` or `Result::is_ok` items. It suggests replacing those filters with `.flatten()` when the iterator item type is `Option<_>` or `Result<_, _>`.

## Important APIs/Data Structures
The main entry point is `check(cx, expr, filter_arg, filter_span)`. `FilterType` distinguishes `IsSome` from `IsOk`. `is_method` recognizes direct method calls, fully qualified type-relative calls, function paths, and closures that call `is_some` or `is_ok` on the closure parameter.

## Control Flow
`check` delegates to `expression_type`. That helper verifies the call belongs to `Iterator`, skips cases already covered by a following `.map()`, rejects spans containing comments, extracts the iterator item type, then matches the filter argument against `Option::is_some` or `Result::is_ok`. Matching cases emit `ITER_FILTER_IS_SOME` or `ITER_FILTER_IS_OK` with a `flatten()` suggestion.

## Dependencies
Relies on `clippy_utils` for diagnostics, source indentation, parent-expression lookup, block peeling, comment detection, diagnostic item checks, and iterator item type extraction. It uses HIR expression forms and Rust type-checking results.

## Integration Points
This file is called by the methods lint dispatcher when it sees a `filter` method call. It shares lint declarations from the parent module and intentionally avoids duplicate diagnostics with specialized map-related lints.

## Risks
False positives are managed by ensuring closure parameters are the actual receiver or argument of the method call. Suggestions use placeholder applicability because replacing a filter with `flatten` may change item types or downstream expectations.

## Test/Build Signals
Expected tests should include closures, function paths, fully qualified calls, comments between methods, and `filter(...).map(...)` chains. Build coverage depends on Clippy lint UI tests exercising emitted suggestions and applicability.
