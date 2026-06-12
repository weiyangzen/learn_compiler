# Research: sources/rust-clippy/clippy_lints/src/unnecessary_mut_passed.rs

## Purpose
Defines `UNNECESSARY_MUT_PASSED`, warning when a mutable borrow is passed to a parameter that only requires an immutable reference or raw pointer.

## Important APIs/Data Structures
`check_expr` dispatches calls and method calls; `check_arguments` compares argument expressions with function parameter types.

## Control Flow
The pass skips expansions, resolves function or method type signatures, zips arguments with parameters, and when a parameter is immutable but the argument is `&mut x`, it computes the source span for `mut` and suggests removing it.

## Dependencies
Uses HIR call/method forms, typeck dependent def IDs, rustc function signatures, source-span text utilities, and diagnostics.

## Integration Points
Registered as a late expression lint for both free calls and methods.

## Risks
Span extraction must handle parentheses and macro oddities. Function type normalization is limited to `is_fn` signatures, so callable trait objects/closures are outside scope.

## Test/Build Signals
Test functions, methods including receiver position, refs and raw pointers, parenthesized borrows, macros, mutable-required parameters, and non-function callees.
