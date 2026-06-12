# Research: sources/rust/compiler/rustc_trait_selection/src/traits/util.rs

## Purpose

`util.rs` collects reusable trait-system helpers for alias expansion, supertrait upcasting, callable/coroutine trait-ref construction, specialization finality checks, placeholder replacement, and sizedness fast paths. It also re-exports utility APIs from `rustc_infer` and placeholder replacers from the next trait solver.

## Important APIs and Data Structures

- `expand_trait_aliases()` expands trait aliases from clauses into explicit trait and projection predicates while preserving spans for diagnostics.
- `upcast_choices()` returns supertrait refs that can upcast a source trait ref to a target trait.
- `closure_trait_ref_and_return_type()`, `coroutine_trait_ref_and_outputs()`, `future_trait_ref_and_outputs()`, `iterator_trait_ref_and_outputs()`, and `async_iterator_trait_ref_and_outputs()` synthesize lang-trait refs and associated output/yield/return types.
- `impl_item_is_final()` checks item and container defaultness for specialization.
- `TupleArgumentsFlag` controls whether closure/fn inputs are packed into a tuple.
- `with_replaced_escaping_bound_vars()` temporarily replaces escaping bound variables with placeholders around a callback.
- `sizedness_fast_path()` proves obvious `Sized`/`MetaSized` predicates without full solver work.
- `lazily_elaborate_sizedness_candidate()` treats a matching `Sized` candidate as a `MetaSized` candidate when sizedness elaboration is intentionally skipped.

## Control Flow

Trait alias expansion uses a queue of clauses and span stacks. Trait clauses targeting aliases enqueue instantiated explicit super predicates; non-alias trait clauses are collected. Projection clauses are anonymized for deduplication and collected with the projection span. Non-trait/projection clauses are ignored.

Callable and coroutine helpers assert that `Self` has no escaping bound vars, build the appropriate `TraitRef`, and return it with output data from the signature. Placeholder replacement checks whether a value has escaping bound vars, replaces them with placeholders before invoking the callback, then maps placeholders back to the original bound variables.

The sizedness fast path recognizes positive `Sized` or `MetaSized` trait predicates. It accepts trivially sized self types immediately, or scans caller bounds for an exact positive bound on a param/placeholder self type. `MetaSized` can also be satisfied by a matching positive `Sized` caller bound. Lazy elaboration similarly rewrites a positive `Sized` candidate into the obligation's `MetaSized` trait when the args may unify.

## Dependencies

The helpers depend on `TyCtxt` trait metadata, `rustc_middle::ty` predicates, trait refs, signatures, `Unnormalized`, `SizedTraitKind`, and fast-reject `DeepRejectCtxt`. They use `rustc_hir::LangItem`, `DefId`, `Span`, `FxHashSet`, `SmallVec`, `VecDeque`, and next-solver placeholder replacement utilities. Supertrait traversal is re-exported from `rustc_infer::traits::util`.

## Integration Points

Selection and confirmation use the callable/coroutine helpers to confirm `Fn*`, `Coroutine`, `Future`, `Iterator`, and `AsyncIterator` candidates. Object safety and dyn-trait handling use trait alias expansion and supertrait/upcast helpers. `sizedness_fast_path()` is called from selection evaluation before full candidate assembly, while `lazily_elaborate_sizedness_candidate()` is used when confirming param and projection candidates. Specialization and associated item selection can use `impl_item_is_final()` to reason about defaultness.

## Risks

Trait alias expansion intentionally does not deduplicate trait predicates because duplicated principals affect dyn-object legality, but it does deduplicate projections; changing this can alter object-safety diagnostics. Placeholder replacement is documented as a workaround for lazy normalization and should not be spread without type-system review. Sizedness fast paths must only accept obligations that the full solver would prove; overly broad checks are unsound, while overly narrow checks hurt performance. Callable helper argument packing must match the trait definitions exactly.

## Test and Build Signals

Signals include trait alias object-safety tests, supertrait upcasting tests, closure/fn/coroutine trait selection tests, specialization final/default item tests, HRTB normalization tests involving escaping bound vars, and performance-sensitive trait-heavy crates where `Sized` proof frequency matters. Failures may appear as duplicate/missing dyn principals, wrong callable output obligations, incorrect `MetaSized` behavior, or regression in trait solver query counts.
