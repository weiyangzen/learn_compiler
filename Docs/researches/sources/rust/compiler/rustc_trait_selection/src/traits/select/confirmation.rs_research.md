# Research: sources/rust/compiler/rustc_trait_selection/src/traits/select/confirmation.rs

## Purpose

`confirmation.rs` turns a previously selected `SelectionCandidate` into an `ImplSource` and the nested obligations required to justify it. Candidate assembly and evaluation only decide that a candidate may apply; confirmation performs the non-probed unification of trait refs, instantiates impl or builtin data, checks output-like parameters, and returns obligations that fulfillment must prove.

## Important APIs and Data Structures

- `SelectionContext::confirm_candidate()` is the dispatch point from candidate kind to concrete `ImplSource`.
- `confirm_impl_candidate()` and `vtable_impl()` rematch an impl, instantiate its generic args, normalize impl predicates, and produce `ImplSourceUserDefinedData`.
- `confirm_builtin_candidate()`, `confirm_auto_impl_candidate()`, `confirm_fn_pointer_candidate()`, closure/coroutine/future/iterator confirmers, and unsize confirmers implement compiler-provided trait behavior.
- `equate_trait_refs()` normalizes expected and found trait refs together, equates them, and converts mismatch into `SelectionError::SignatureMismatch`.
- `confirm_projection_candidate()` and `confirm_param_candidate()` confirm item-bound and where-clause candidates.
- Key data types are `PolyTraitObligation`, `TraitObligation`, `PredicateObligations`, `ImplSource`, `BuiltinImplSource`, `Normalized`, `GenericArgsRef`, `Ty`, and `SelectionError`.

## Control Flow

`confirm_candidate()` pattern matches every `SelectionCandidate`. Simple builtin candidates call `confirm_builtin_candidate()` and return `ImplSource::Builtin`. Param and projection candidates return `ImplSource::Param` with obligations from matching the selected bound. User impl candidates rematch the impl outside a probe, then call `vtable_impl()` to collect normalized impl predicates plus normalization obligations from matching.

Builtin confirmation splits by language trait or builtin coercion shape. Sized, MetaSized, Copy, Clone, FusedIterator, Destruct-like traits, and auto traits derive obligations over constituent types. Callable candidates synthesize the appropriate `Fn*` or async-fn trait ref and use `equate_trait_refs()` to relate it to the obligation. Coroutine-backed `Future`, `Iterator`, `AsyncIterator`, and `Coroutine` candidates synthesize trait refs from coroutine signatures. Unsize confirmation branches over dyn-to-dyn, concrete-to-dyn, array-to-slice, and ADT tail-unsizing forms.

## Dependencies

This file depends on candidate kinds and helper methods from `select/mod.rs`, normalization helpers from `traits::normalize`, callable/coroutine trait-ref constructors from `traits::util`, and obligation/source types from `crate::traits`. It uses `rustc_middle::ty` for type structure, `rustc_hir::LangItem` for builtin trait identity, `rustc_transmute` for transmutability conditions, and inference APIs such as `enter_forall_and_leak_universe`, `instantiate_binder_with_fresh_vars`, `at().eq()`, `at().sup()`, and `DefineOpaqueTypes`.

## Integration Points

`select/mod.rs` calls `confirm_candidate()` both during final selection and inside candidate evaluation probes. The returned `Selection` is later consumed by fulfillment and codegen/vtable construction through `ImplSource`. The impl path integrates with specialization by preserving selected impl args and nested obligations. The object and unsize paths integrate with dyn compatibility, object projection bounds, `CoerceUnsized`, and trait upcasting. The transmutability path delegates structural layout questions to `rustc_transmute` but converts its answer into ordinary trait and outlives obligations.

## Risks

Confirmation runs outside a probe during real selection, so failed assumptions from evaluation become hard compiler bugs in paths that should have been proven matchable. Binder handling is delicate: many paths leak universes or instantiate higher-ranked binders before normalization and equality. Callable traits treat input arguments as output-like for selection, so `equate_trait_refs()` is responsible for high-quality signature mismatch errors after a candidate is chosen. Builtin unsizing and dyn-object confirmation must preserve object safety, projection-bound, lifetime, and auto-trait semantics. Any missing nested obligation can incorrectly accept an impl source; any extra obligation can reject valid programs or change inference.

## Test and Build Signals

Useful signals include `x.py test compiler/rustc_trait_selection` and UI tests around trait selection, closures, async closures, generators/coroutines, `Future`/`Iterator`, object safety, unsizing, trait upcasting, `Copy`/`Clone`/`Sized`, auto traits, and transmutability. Build failures often show as mismatched `ImplSource` shapes, missing lang items, or borrow/type errors in confirmation helpers. Runtime test failures usually surface as E0277/E0308 differences, signature mismatch diagnostics, wrong ambiguity behavior, or ICEs from `bug!`/`span_bug!` in supposedly unreachable confirmation paths.
