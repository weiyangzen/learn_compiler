# Research: sources/rust-clippy/clippy_lints/src/methods/mut_mutex_lock.rs

## Purpose
This file implements `MUT_MUTEX_LOCK`, which detects calls to `Mutex::lock` through an exclusive mutable reference. If the caller already has `&mut Mutex<T>`, locking is unnecessary because exclusive access allows using `get_mut` instead.

## Important APIs/Data Structures
The public surface is `pub(super) fn check(cx, ex, recv, name_span)`. It uses `expr_custom_deref_adjustment` to inspect explicit or compiler-inserted deref behavior, `peel_and_count_ty_refs` to determine whether the receiver type contains a mutable reference, and rustc's `type_dependent_def_id`/`impl_of_assoc` to identify the actual method implementation. The diagnostic uses `span_lint_and_sugg` with `Applicability::MaybeIncorrect` and replaces the method name span with `get_mut`.

## Control Flow
The checker runs only for `.lock()` calls routed by `mod.rs`. It first allows cases with no custom deref adjustment or a mutable deref adjustment. It then requires the peeled receiver type to have `Some(Mutability::Mut)`, proving the call is made through mutable access. Finally it resolves the method's impl and checks whether the impl self type is the `Mutex` diagnostic item. If all gates pass, it emits a suggestion on the method identifier.

## Dependencies
The lint depends on `clippy_utils::expr_custom_deref_adjustment`, `clippy_utils::ty::peel_and_count_ty_refs`, `clippy_utils::res::MaybeDef`, rustc HIR expressions, `LateContext`, spans, and the `sym::Mutex` diagnostic item. It depends on `super::MUT_MUTEX_LOCK` for the lint declaration.

## Integration Points
`Methods::check_methods` calls this checker from the `(sym::lock, [])` arm with the current method expression, receiver, and method-name span. The lint relies on the central dispatcher to prefilter macro-expanded receivers and arguments via `method_call`. It integrates with rustc type resolution to avoid matching unrelated `lock` methods.

## Risks
The suggestion is only maybe-correct because replacing `lock` with `get_mut` changes return and poisoning behavior: `Mutex::lock` returns a guard and may block, while `get_mut` returns direct mutable access wrapped in a lock result. Custom deref cases are subtle; an incorrect deref classification could either miss valid cases or suggest `get_mut` where the method call is not actually on `Mutex`. The diagnostic item check is essential to avoid false positives on user-defined `lock` methods.

## Test/Build Signals
Tests should cover `std::sync::Mutex` behind `&mut`, nested references, custom deref receivers, and non-`Mutex` types with `.lock()`. UI output should confirm the suggestion targets only the method name and uses `MaybeIncorrect`. Build failures would most likely come from rustc type API changes around deref adjustments, `impl_of_assoc`, or diagnostic-item lookup.
