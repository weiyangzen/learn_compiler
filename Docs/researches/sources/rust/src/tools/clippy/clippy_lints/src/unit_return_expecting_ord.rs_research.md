# Research: sources/rust/src/tools/clippy/clippy_lints/src/unit_return_expecting_ord.rs

## Purpose
This lint detects closures passed to APIs expecting an `Ord` or `PartialOrd` return value when the closure actually returns unit, often due to an accidental trailing semicolon.

## Important APIs/Data Structures
The pass is `UnitReturnExpectingOrd`. Helpers include `get_trait_predicates_for_trait_ids`, `get_projection_pred`, `get_args_to_check`, and `check_arg`.

## Control Flow
`check_expr` focuses on method calls with path or closure arguments. It resolves the called method's type-dependent definition, inspects generic predicates to find `FnMut` arguments whose output type is constrained by `Ord` or `PartialOrd`, then checks those arguments for closure bodies returning `()`. If the closure body ends with a semicolon statement, it points help at the semicolon.

## Dependencies
It depends on rustc generic predicate APIs, projection predicates for closure output, lang items for `FnMut` and `PartialOrd`, diagnostic item `Ord`, closure type data, HIR body lookup, and diagnostics.

## Integration Points
This standalone `LateLintPass` catches APIs like sorting methods where unit implements `Ord` and therefore type-checks despite likely being wrong.

## Risks
The predicate analysis is complex and tied to rustc's representation of callable bounds. Intentional unit ordering closures may be false positives, as noted in the lint documentation.

## Test/Build Signals
Tests should cover `sort_by_key`-style methods, `Ord` and `PartialOrd` bounds, closures with and without trailing semicolons, non-closure arguments, missing diagnostic/lang items, and multiple callable arguments. Build risk is high around generic predicate and closure signature APIs.
