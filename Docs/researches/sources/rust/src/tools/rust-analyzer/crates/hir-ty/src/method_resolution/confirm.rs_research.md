# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/method_resolution/confirm.rs

## Purpose

`method_resolution/confirm.rs` performs the confirmation phase after probing has selected a method candidate. It commits receiver adjustments, instantiates receiver and method generics, creates the final callable signature, unifies the actual receiver with the method receiver, checks special cases, and registers obligations needed for type checking.

## Important APIs/Data Structures

- `InferenceContext::confirm_method` is the public confirmation entry for a `probe::Pick`.
- `ConfirmContext` carries the mutable inference context, selected candidate `FunctionId`, and call expression id.
- `ConfirmResult` returns the `MethodCallee`, whether an illegal `Self: Sized` bound was detected, and the finalized receiver adjustments.
- `adjust_self_ty` replays autoderef with tracking and applies selected autoref, unsizing, or mutable-to-const raw pointer adjustment.
- `fresh_receiver_args` constructs generic arguments for the impl, trait, object, or where-clause receiver side of the pick.
- `instantiate_method_args` reuses `lower::path::substs_from_args_and_bindings` through a method-call-specific `GenericArgsLowerer`.
- `instantiate_method_sig`, `unify_receivers`, and `add_obligations` finalize the signature and register predicates and well-formedness obligations.

## Control Flow

Confirmation begins by extracting the function candidate from the pick; non-function candidates are rejected because confirmation is only for method calls. It then repeats autoderef on the original receiver type and commits the selected number of dereferences and optional receiver adjustment. Autoref adjustments create a fresh region and, for array-to-slice cases, append a pointer unsize adjustment. Raw `*mut T` to `*const T` picks become a pointer cast adjustment.

Next, the confirmer builds receiver-side generic arguments according to the pick kind. Inherent impls get fresh impl args, trait picks get fresh trait args, where-clause picks instantiate the bound trait ref, and object picks extract the principal trait from the autoderef chain and upcast it when needed. Method-specific generic arguments are then lowered from explicit call generics or inference variables, with parent args supplied from the receiver side.

The selected function signature and predicates are instantiated with all args, late-bound regions are replaced with fresh inference variables, and `Self: Sized` predicates over dynamic self types are detected. Receiver unification happens before method predicates are registered so candidate guessing does not prematurely constrain `Self`. If no illegal sized bound was found, method predicates, argument well-formedness, and function input/output well-formedness obligations are registered.

## Dependencies

This file depends on the probe result model, `MethodCallee`, HIR generic argument syntax, generic parameter metadata, callable signatures and predicates from the database, `InferenceContext`, adjustment types, path generic lowering helpers, next-solver `InferCtxt`, `FnSig`, `GenericArgs`, `TraitRef`, `Ty`, `Const`, `Region`, obligations, and trait-object upcast utilities.

## Integration Points

Probe determines which method might apply; confirmation makes that choice visible to inference by writing adjustments and obligations. `lookup_method_including_private` consumes `ConfirmResult` to store the method resolution and adjusted receiver expression. The method-call generic lowerer shares the same substitution algorithm used for ordinary path lowering, keeping turbofish behavior aligned across paths and calls.

## Risks

Receiver adjustment replay must exactly match the probe result; mismatches produce incorrect expression adjustments. Object picks rely on dyn compatibility and principal trait extraction from the autoderef chain, so invalid object receiver handling can panic or create error substitutions. Predicate registration is deliberately delayed until after receiver unification; moving trait-system work earlier can degrade diagnostics or overconstrain inference. Illegal `drop` calls and shadowed supertrait item lints are present as FIXME hooks, so behavior may be incomplete compared with rustc.

## Test/Build Signals

Signals include tests for method-call receiver adjustments, two-phase autoref borrows, array-to-slice method dispatch, `*mut` to `*const` receiver methods, trait-object method calls and upcasts, turbofish generics on methods, where-clause method calls, illegal `Self: Sized` on dyn receivers, explicit `drop` calls, and shadowed supertrait methods. Build coverage should include inference diagnostics because this file emits method-call generic count/order diagnostics.
