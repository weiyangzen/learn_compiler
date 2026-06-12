# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/mut_mutex_lock.rs

## Purpose
This helper implements `MUT_MUTEX_LOCK`, which warns when code calls `lock()` on a mutable reference to a `Mutex`. A mutable reference already has exclusive access, so `get_mut()` is the clearer operation.

## Important APIs/Data Structures
- `check(cx, ex, recv, name_span)` is the module entry point from the method dispatcher.
- `expr_custom_deref_adjustment` determines whether the receiver has a custom deref adjustment and whether it is mutable.
- `peel_and_count_ty_refs` inspects reference layers and mutability on the receiver type.
- `MaybeDef` helpers allow checking the method implementation type against the `Mutex` diagnostic item.
- `span_lint_and_sugg` emits the replacement suggestion.

## Control Flow
The check first accepts only receivers with no custom deref adjustment or a mutable one. It then peels receiver references and requires a mutable reference at the relevant layer. It resolves the called method's def-id, obtains the associated impl, and verifies that the impl type is the diagnostic `Mutex`. If all gates pass, it suggests replacing `lock` with `get_mut` at the method-name span.

## Dependencies
The helper depends on `clippy_utils` for diagnostics, deref-adjustment analysis, and type peeling; on `rustc_hir` for expressions and mutability; on `LateContext` for typeck/TCX access; and on `rustc_span::sym::Mutex` for diagnostic item matching.

## Integration Points
`mod.rs` calls this helper for zero-argument `.lock()` method calls. It passes the whole call expression, receiver, and method-name span. The lint constant is imported from `super::MUT_MUTEX_LOCK`.

## Risks
The suggestion is `MaybeIncorrect` because `Mutex::get_mut` has different return shape and poisoning behavior than `lock`, so downstream code may require edits. False positives are controlled by ensuring the associated impl is actually `Mutex`, but custom deref behavior and reference peeling remain sensitive to typeck details.

## Test/Build Signals
Relevant UI tests should cover `&mut Mutex<T>.lock()`, non-mutable `Mutex::lock`, custom deref cases, and suggestion applicability. Compile-time signals include availability of `sym::Mutex` and Clippy utility APIs used for type inspection.

