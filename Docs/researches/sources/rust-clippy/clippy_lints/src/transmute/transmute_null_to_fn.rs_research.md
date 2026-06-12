# Research: sources/rust-clippy/clippy_lints/src/transmute/transmute_null_to_fn.rs

## Purpose
Implements the helper for `TRANSMUTE_NULL_TO_FN`. It catches known null values transmuted into function pointer types, which is undefined behavior.

## Important APIs/Data Structures
The exported `check` receives the transmute expression, argument expression, and destination type. `lint_expr` emits the diagnostic and help. `peel_casts` removes nested cast expressions before matching.

## Control Flow
`check` first requires `to_ty.is_fn()`. It peels casts from the argument, then detects three known-null shapes: paths const-evaluating to raw pointer zero, calls to diagnostic item `ptr_null`, and integer literal zero. Matching cases emit the lint and return `true`; otherwise it returns `false`.

## Dependencies
It depends on constant evaluation, pointer/null diagnostic items, integer literal helpers, HIR calls/paths/casts, function-pointer type detection, and the parent lint id.

## Integration Points
This helper is invoked from the central transmute pass alongside broader `transmuting_null` checks. It specializes the destination-function-pointer case with a help message recommending `Option<fn(...)>`.

## Risks
The file explicitly notes it cannot catch variables that are known null without MIR const propagation. It also only handles destination types reported by `is_fn`.

## Test/Build Signals
No inline tests are present. UI tests should cover null literals, casts, `ptr::null`, const null paths, non-null pointers, variables holding null, and non-function destinations.
