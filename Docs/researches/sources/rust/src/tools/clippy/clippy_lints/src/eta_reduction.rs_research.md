# Research: sources/rust/src/tools/clippy/clippy_lints/src/eta_reduction.rs

## Purpose
Defines `REDUNDANT_CLOSURE` and `REDUNDANT_CLOSURE_FOR_METHOD_CALLS`, detecting closures such as `|x| f(x)` or `|x| x.method()` that can be replaced by the callee or method reference.

## Important APIs/Data Structures
`EtaReduction` is a `LateLintPass`. `check_closure`, `check_inputs`, `check_sig`, `has_late_bound_to_non_late_bound_regions`, and `ty_has_static` perform most safety filtering.

## Control Flow
The pass examines arguments of calls and method calls. `check_closure` accepts only simple inferred closures with default returns, skips macro bodies except `|| vec![]`, skips adjusted closure bodies, compares closure parameters to call arguments, and validates function signatures. It rejects unsafe, `#[track_caller]`, incompatible lifetime binding, async-fn-trait, generic parameter, and problematic `'static` cases. Method-call closures become `Type::method` suggestions.

## Dependencies
Uses rustc typeck adjustments, closure signatures, inference APIs, local usage checks, snippet utilities, `VecArgs`, and method type path resolution from `clippy_utils`.

## Integration Points
Runs over HIR expressions and emits suggestions on the closure span. It integrates with no-std handling for `Vec::new`.

## Risks
Subtle lifetime, receiver adjustment, and callable trait behavior can make equivalent-looking replacements fail. The code has many conservative guards to avoid invalid fixes.

## Test/Build Signals
Tests should cover plain functions, closures, function pointers, method references, `track_caller`, unsafe functions, mutable closure reuse, reborrows, `vec![]`, generic callees, async callables, and late-bound lifetimes.
