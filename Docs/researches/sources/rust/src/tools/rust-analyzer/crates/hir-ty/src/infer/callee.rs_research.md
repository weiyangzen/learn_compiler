# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/callee.rs

## Purpose

This file implements inference for call expressions. It determines whether a callee expression is a builtin function/function pointer, a closure or coroutine closure whose call resolution must be deferred, or an overloaded call through `Fn*`/`AsyncFn*` traits. It then checks call arguments, writes adjustments and method resolutions, handles legacy const generics, and finalizes deferred closure call resolutions once closure kind inference is available.

## Important APIs/Data Structures

- `CallStep<'db>` describes the selected call mechanism: `Builtin(Ty)`, `DeferredClosure(ExprId, FnSig)`, or `Overloaded(MethodCallee)`.
- `InferenceContext::infer_call` is the main entry point for a call expression.
- `try_overloaded_call_step` examines the current autoderef target and decides whether it can be called directly, deferred, or through a call trait.
- `try_overloaded_call_traits` searches lang item call traits and methods in priority order, returning an optional autoref adjustment plus `MethodCallee`.
- `check_legacy_const_generics` detects functions with legacy const generic argument positions and infers those argument expressions separately.
- `confirm_builtin_call`, `confirm_deferred_closure_call`, and `confirm_overloaded_call` check arguments and return output types for each call mechanism.
- `DeferredCallResolution` stores enough state to reconcile a closure/coroutine closure call after upvar analysis determines the closure kind.

## Control Flow

`infer_call` first infers the callee expression without expectation, structurally resolves its type, and runs autoderef over it. At each deref step, `try_overloaded_call_step` checks for direct callable types (`FnDef`/`FnPtr`), unresolved local closures or coroutine closures needing deferred resolution, special reference handling for `&mut impl FnMut`, unresolved type variables, errors, and finally call trait overloads.

For direct function definitions or pointers, it records autoderef adjustments and confirms a builtin call. For unresolved closures and coroutine closures, it instantiates the closure signature with fresh variables, records `DeferredCallResolution`, and immediately checks arguments against the known signature. For overloaded calls, it searches `Fn`, `FnMut`, `FnOnce`, and async equivalents, with async traits preferred for coroutine closures. If no call path is found, all arguments are still inferred with no expectations and an `ExpectedFunction` diagnostic is emitted unless a type-known diagnostic was already produced.

Builtin confirmation instantiates the callable signature, replaces late-bound regions with fresh variables, handles legacy const generics, checks arguments, adds tuple/sized obligations for RustCall ABI, and returns the signature output. Overloaded confirmation skips the receiver input, checks tupled arguments, writes method resolution for the call expression, and returns method output.

`DeferredCallResolution::resolve` runs after closure kind is known. It redoes call trait lookup without argument shape, equates the previously used signature with the selected method signature, combines old autoderef adjustments with the final autoref, and writes method resolution.

## Dependencies

This file depends on `hir_def` callable/function signatures, lang items for `Fn*` and `AsyncFn*` traits and methods, shared autoderef machinery, `method_resolution::MethodCallee`, `InferenceContext` argument checking from the expression module, and next-solver types/signatures/obligations. It uses `rustc_abi::ExternAbi` for RustCall-specific handling and `tracing::debug` for deferred resolution diagnostics.

## Integration Points

`infer_call` is called from expression inference for call syntax. It writes expression adjustments on the callee expression, method resolutions on overloaded call expressions, diagnostics into the inference context, and obligations into `InferenceTable`. Deferred resolutions integrate with closure analysis: the main inference finalization asserts that deferred call resolutions are empty after `closure_analyze`, so this module and closure upvar inference must stay coordinated.

## Risks

Call trait priority is intentionally heuristic and affects closure kind inference; changes can make closures more restrictive or choose async vs non-async traits differently. Deferred closure resolution assumes a suitable call trait implementation exists once closure kind is known, and panics if `FnOnce` lang item exists but lookup fails. Legacy const generics are only partly implemented: const argument expressions are inferred, but evaluation/unification with const args is marked FIXME. Some ABI checks are absent because rust-analyzer does not depend on rustc target ABI mapping.

## Test/Build Signals

Correctness is signaled by call-expression inference tests covering direct calls, function pointers, closure calls, async closures, overloaded `Fn` implementations, legacy const generics, arity diagnostics, and RustCall tuple argument handling. Build signals include lang item API stability, `MethodCallee` shape, next-solver signature APIs, and expression argument-checking APIs.
