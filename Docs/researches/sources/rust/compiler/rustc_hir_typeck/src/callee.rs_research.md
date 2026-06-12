# Research: sources/rust/compiler/rustc_hir_typeck/src/callee.rs

## Purpose

This file type-checks call expressions. It distinguishes builtin function calls, function pointers, closures whose call kind is not yet known, coroutine closures, and overloaded calls through `Fn*` or `AsyncFn*` traits. It also enforces callable ABI restrictions and emits invalid-callee diagnostics.

## Important APIs and Data Structures

- `check_legal_trait_for_method_call` rejects explicit destructor calls and ensures trait coherence before method calls.
- `CallStep` represents a resolved call path: `Builtin`, `DeferredClosure`, or `Overloaded`.
- `FnCtxt::check_expr_call` is the main call-expression checker.
- `try_overloaded_call_step` combines autoderef with builtin, deferred closure, and overloaded-call probing.
- `try_overloaded_call_traits` probes `Fn`, `FnMut`, `FnOnce`, `AsyncFn`, `AsyncFnMut`, and `AsyncFnOnce`.
- `confirm_builtin_call`, `confirm_deferred_closure_call`, and `confirm_overloaded_call` type-check arguments and return the output type.
- `DeferredCallResolution` records closure calls until closure kind inference is complete.
- `enforce_context_effects` registers const-effect obligations for conditionally const calls.

## Control Flow

`check_expr_call` checks the callee expression, runs autoderef step by step, and attempts to classify the callee. Builtin function definitions and pointers apply autoderef adjustments directly. Local closures or coroutine closures with unknown kind record a deferred resolution but still use their known signature to check arguments. Other callable values are probed against call traits, adding an autoref adjustment when the selected trait method takes `&self` or `&mut self`.

After classification, the checker validates ABI callability, registers autoderef obligations, checks arguments against the selected signature, registers output well-formedness, and returns the output type. If no callable path exists, it checks arguments without expectations, attempts method-call suggestions, and emits invalid-callee diagnostics.

Deferred resolution later reprobes the closure once its kind is known, equates the earlier signature with the selected trait method signature, applies accumulated adjustments, and records the method call.

## Dependencies

The file depends on HIR call nodes and lang items, autoderef, method probing, trait selection evaluation, inference obligations, ABI canonicalization from `rustc_target`, type adjustments, diagnostic errors, source snippets, and expectation/argument-checking helpers from the local typeck crate.

## Integration Points

Expression checking calls `check_expr_call` for `hir::ExprKind::Call`. Method lookup supplies overloaded-call candidates. Upvar/closure-kind inference triggers `DeferredCallResolution::resolve`. `write_method_call_and_enforce_effects`, `check_argument_types`, and `typeck_results` connect call classification to later MIR and diagnostics.

## Risks

The order of probing `Fn*` and `AsyncFn*` traits affects inference and closure call permissiveness. Deferred closure calls must be reconciled with final closure kind or recorded adjustments become wrong. ABI rejection must taint invalid platform ABIs without masking real errors. Invalid-callee diagnostics inspect many syntactic cases and can produce misleading suggestions if spans or adjusted types are unavailable.

## Test/Build Signals

Signals include UI tests for calling functions, fn pointers, closures, async closures, overloaded `Fn*` implementors, invalid callees, explicit destructor calls, unit variant construction, bad array tuple syntax, and ABI call restrictions. Internal signals include resolved deferred calls after closure analysis and output well-formedness obligations appearing for calls.
