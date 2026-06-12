# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/filter_map_bool_then.rs

## Purpose
Detects `filter_map` closures using `bool::then` or `then_some`, where `filter` plus `map` is usually clearer.

## Important APIs/Data Structures
`check` uses helpers `find_bindings_from_pat` and `can_filter_and_then_move_to_closure` to validate captures and movement.

## Control Flow
It finds `filter_map` closure bodies calling `cond.then(|| value)` or `then_some(value)`, checks capture safety and Copy/move behavior, then suggests a `filter(...).map(...)` split.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
