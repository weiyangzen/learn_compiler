# Research: sources/rust/compiler/rustc_trait_selection/src/traits/dyn_compatibility.rs

## Purpose

This file determines whether a trait can be used as a trait object, formerly called object safety and now named dyn compatibility. It also decides whether individual associated methods are vtable-safe and records specific violations for diagnostics.

## Important APIs/data structures

- `hir_ty_lowering_dyn_compatibility_violations` provides an early, limited check usable during HIR type lowering.
- `dyn_compatibility_violations` is the provider-backed full trait check.
- `is_dyn_compatible` is the query predicate for whether the violation list is empty.
- `is_vtable_safe_method` checks whether a method can be called through a trait object.
- `dyn_compatibility_violations_for_assoc_item` classifies associated const, function, and type violations.
- `virtual_call_violations_for_method` validates method shape: receiver, generics, `Self` references, RPITIT/async returns, C variadic, and where clauses.
- `receiver_is_dispatchable` proves the receiver supports dispatch from an erased `Self` using `DispatchFromDyn` and `Unsize`.
- `IllegalSelfTypeVisitor` and `IllegalRpititVisitor` implement recursive type checks for illegal `Self` and return-position impl-trait-in-trait use.

## Control flow

Full trait checking elaborates all supertrait def IDs and aggregates violations from every trait in that chain. Each trait first checks associated items, skipping final items and items requiring `Self: Sized`. It then checks trait-level blockers: explicit `Self: Sized`, forced dyn-incompatibility, illegal `Self` in super predicates or associated type bounds, non-lifetime binders in super predicates, and unconditional const supertraits.

Method checking starts with the function signature. Static methods immediately produce a static-method violation with suggestions when local HIR is available. Remaining checks scan non-receiver inputs, output, RPITIT/async returns, variadic ABI, method-level generic type/const parameters, dispatchability of the receiver, and where clauses referencing `Self` in unsupported ways. Receiver dispatch constructs a synthetic parameter `U`, adds `Self: Unsize<U>`, `U: Trait`, and `U: MetaSized` to a normalized param env, then asks whether `Receiver: DispatchFromDyn<Receiver[Self => U]>` must hold modulo regions.

The illegal-`Self` visitor permits projections through the current trait or its supertraits when projections are allowed, because those associated items can be specified in the object type. Other references to the erased `Self` break traversal and become violations.

## Dependencies

The file relies on `rustc_middle::ty` queries for associated items, predicates, generics, lang items, bounds, signatures, defaultness, and HIR access. It uses `normalize_param_env_or_error`, `InferCtxt` predicate evaluation, trait utility functions for supertraits, and provider registration through `rustc_middle::query::Providers`.

## Integration points

`provide` registers `dyn_compatibility_violations`, `is_dyn_compatible`, and `generics_require_sized_self`. `mod.rs` re-exports the assoc-item checker, HIR-lowering check, and vtable-safe method API. Fulfillment uses `tcx.is_dyn_compatible` when processing `PredicateKind::DynCompatible`. Vtable construction and diagnostics consume `is_vtable_safe_method` and detailed violation enums.

## Risks

The main risk is accepting a method that cannot be soundly dispatched or rejecting a legal object-safe pattern. Receiver dispatch depends on accurate synthetic `dyn Trait` emulation and synchronized behavior with later receiver-correctness checks. The distinction between legal associated projections and illegal `Self` references is subtle, especially across supertraits, associated consts, RPITIT, async functions, and generic associated items. Query cycles are avoided by not constructing a real `dyn Trait`; changing that path can reintroduce cycles.

## Test/build signals

Strong signals include UI tests for object safety/dyn compatibility diagnostics, vtable-safe method calls, generic associated types, associated consts under `min_generic_const_args`, RPITIT/async method rejection, receiver forms such as `Rc<Self>` and `Pin<Box<Self>>`, and supertrait `Self` reference cases. Query provider wiring is covered by compiler build and incremental query tests.
