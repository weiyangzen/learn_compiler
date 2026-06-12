# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/closure.rs

## Purpose

This file infers closure, coroutine, and coroutine-closure signatures and types from annotations and expected types. It deduces argument/return types from `Fn*`, `AsyncFn*`, dynamic trait objects, opaque predicates, and future-output obligations; constructs solver closure/coroutine argument packs; checks closure bodies with the right return/yield/resume context; and prepares data needed by later closure capture analysis.

## Important APIs/Data Structures

- `ClosureSignatures<'db>` stores both the externally visible bound signature and the liberated in-body signature.
- `InferenceContext::infer_closure` is the main entry point for closure-like expressions.
- `poll_option_ty` builds `Poll<Option<T>>` for async generators.
- `deduce_closure_signature` extracts expected signature and expected closure kind from expected type shapes.
- `deduce_closure_signature_from_predicates` elaborates predicates on an expected self type and looks for `Fn*`/`AsyncFn*` trait and projection clues.
- `deduce_sig_from_projection`, `extract_sig_from_projection`, and `extract_sig_from_projection_and_future_bound` recover function signatures from `FnOnce::Output`, `AsyncFnOnce::Output`, and two-part `FnOnce -> Fut` plus `Future<Output = T>` bounds.
- `sig_of_closure`, `sig_of_closure_with_expectation`, and `sig_of_closure_no_expectation` combine expected signatures with user-provided closure parameter/return annotations.
- `merge_supplied_sig_with_expectation` validates annotations against the expected signature in a transaction.
- `deduce_future_output_from_obligations` and `deduce_future_output_from_projection` recover async function body return types from pending future obligations.

## Control Flow

`infer_closure` starts by inspecting the expected type, if any. It structurally resolves that type and calls `deduce_closure_signature`, which handles opaque predicates, dynamic trait object projection bounds, inference-variable obligations, and direct function pointer expectations. From this it gets an optional expected `PolyFnSig` and optional closure kind (`Fn`, `FnMut`, or `FnOnce`).

It then computes closure signatures. Without an expectation, `supplied_sig_of_closure` lowers user annotations or creates fresh type variables. With an expectation, the expected signature drives the external closure type, but `merge_supplied_sig_with_expectation` checks user annotations for equality against the liberated expected inputs/output and updates the in-body signature when possible. Mismatched arity falls back to an error signature after still lowering user-written types for diagnostics.

Next, `infer_closure` constructs the actual type. Plain closures tuple their inputs into a `ClosureArgs` function-pointer signature and create a closure kind type from expectation or a fresh variable. Coroutines compute resume, yield, return, kind, and upvar tuple types and create `CoroutineArgs`. Coroutine closures build a coroutine-closure signature parts type, a closure kind type, and an inner coroutine output type suitable for checking the body.

After type construction, argument patterns are inferred against bound input types. The function temporarily swaps inference context state for divergence, return type, return coercion, and resume/yield types, enters a breakable border, infers the closure body as a return expression, then restores the outer context and returns the closure-like type.

## Dependencies

This file depends on `hir_def` closure/coroutine kinds, expression and pattern IDs, type refs, and trait/ADT IDs. It uses `rustc_type_ir` closure, coroutine, binder, predicate, projection, alias, type visitor, and generic argument APIs. It integrates with next-solver types, obligations, inference transactions, bound region instantiation, and solver definition IDs. It uses `InferenceContext` methods from the hub for type lowering, pattern inference, return inference, sized obligations, breakable contexts, and solver variable management.

## Integration Points

Expression inference calls `infer_closure` for closure-like HIR expressions. The returned `TyKind::Closure`, `TyKind::Coroutine`, or `TyKind::CoroutineClosure` later participates in call inference, method resolution, upvar/capture analysis, and final `InferenceResult::closures_data`. Deferred call resolution in `callee.rs` depends on closure kind inference performed after upvar analysis. Async function body checking depends on future-output deduction from return coercion obligations. Lang items for `Fn*`, `AsyncFn*`, `Future`, `FutureOutput`, `Option`, and `Poll` are critical integration points.

## Risks

Signature deduction is best-effort and intentionally avoids inferred signatures that mention the closure's own expected type to prevent occurs-check failures. The comments note limitations around normalizing inferred signatures under the new solver. Async closure support includes subtle handling for `FnOnce -> Fut` plus `Future<Output>` bounds and may under-infer if obligations are not in the expected form. Coroutine closure construction has several fresh kind/upvar variables that must be constrained later by capture analysis. HRTB support is incomplete; `closure_sigs` currently uses `skip_binder` rather than full region liberation.

## Test/Build Signals

Useful signals include closure annotation tests, expected-type propagation tests, `Fn`/`FnMut`/`FnOnce` selection, async closure tests, async function body return inference, generator/async-generator yield typing, closure call deferral tests, and capture analysis tests. Build failures are likely when rustc type-ir closure/coroutine argument structures, lang item names, or next-solver predicate APIs change.
