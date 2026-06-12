# Research: sources/rust/compiler/rustc_hir_typeck/src/fn_ctxt/mod.rs

## Purpose

`mod.rs` defines the `fn_ctxt` module boundary and the core `FnCtxt` type used to type-check function bodies, closures, constants, and other HIR bodies that require inference. It is the central per-body context layered on top of `TypeckRootCtxt`: it stores body-local type-checking state, exposes convenience accessors for diagnostics and obligation causes, delegates root-context access through `Deref`, and implements `HirTyLowerer` so HIR type syntax can be lowered in a function-body context with inference variables and local obligation registration.

The file also defines `LoweredTy`, a small bridge between raw user-written types and normalized types, and initializes never-type fallback behavior from edition defaults or an internal crate attribute.

## Important APIs and Data Structures

- Module declarations: `_impl`, `adjust_fulfillment_errors`, `arg_matrix`, `checks`, `inspect_obligations`, and `suggestions`.
- `FnCtxt<'a, 'tcx>` is the main context. Important fields include:
  - `body_id`: current local body owner.
  - `param_env`: environment for proving obligations while checking the body.
  - `ret_coercion` and `ret_coercion_span`: return-expression coercion aggregation and diagnostic span tracking.
  - `coroutine_types`: coroutine/yield/resume/return type state when applicable.
  - `diverges`, `function_diverges_because_of_empty_arguments`, and `is_whole_body`: divergence and body-checking state.
  - `enclosing_breakables`: break/continue/labeled-block coercion state.
  - `root_ctxt`: shared `TypeckRootCtxt` with inference context, typeck results, locals, and deferred queues.
  - `diverging_fallback_has_occurred`, `diverging_fallback_behavior`, and `diverging_block_behavior`: never-type fallback behavior and diagnostics state.
  - `trait_ascriptions`: lowered trait-ascription clauses from `impl_trait_in_bindings`.
  - `has_rustc_attrs`: cached feature check for internal attributes.
- `FnCtxt::new` initializes all per-body state and derives never-type behavior.
- `FnCtxt::typing_mode`, `dcx`, `cause`, `misc`, `sess`, and `err_ctxt` are common context/diagnostic helpers.
- `impl Deref<Target = TypeckRootCtxt>` lets `FnCtxt` use root-context APIs transparently.
- `impl HirTyLowerer for FnCtxt` supplies lowering behavior that creates inference variables, registers trait-ascription obligations, probes type-parameter bounds, filters inherent associated type candidates, lowers associated item paths, normalizes/records lowered types, and exposes dynamic-compatibility checks.
- `LoweredTy` stores both `raw` and `normalized` forms of a lowered user type.
- `never_type_behavior`, `default_fallback`, and `parse_never_type_options_attr` choose fallback and diverging-block behavior.

## Control Flow

Construction starts with `FnCtxt::new`, which calls `never_type_behavior`, initializes return coercion to absent, sets divergence to `Maybe`, creates an empty `EnclosingBreakables`, stores the shared root context, initializes trait-ascription storage, and caches whether `rustc_attrs` is enabled.

Diagnostic helper flow is straightforward. `cause` and `misc` wrap spans and cause codes with the current `body_id`. `err_ctxt` builds a `TypeErrCtxt` backed by the in-progress typeck results and includes closures for normalizing function signatures and collecting autoderef steps. The function-signature normalizer probes, normalizes through an `ObligationCtxt`, evaluates obligations on ambiguity, resolves variables, and falls back to the original signature if normalization is not clean.

HIR type lowering flow is defined by the `HirTyLowerer` implementation. Region/type/const inference methods allocate fresh inference variables or variables corresponding to generic parameter definitions. `register_trait_ascription_bounds` stores lowered clauses by local HIR id, normalizes them, and registers them as obligations. `probe_ty_param_bounds` extracts caller bounds from the current `param_env` for a specific type parameter.

`select_inherent_assoc_candidates` probes each candidate impl against the requested self type. It normalizes the self type and impl type, checks equality, registers and evaluates impl predicates, preserves fulfillment errors for rejected candidates, and handles escaping bound variables by replacing them in a controlled way. `lower_assoc_item_path` instantiates the trait reference with fresh variables and lowers associated item generic arguments. `probe_adt` normalizes alias types when possible to find an ADT. `record_ty` normalizes lowered types, adds required obligations for projection/free aliases with better HIR causes, and writes the final type to typeck results.

Never-type behavior is selected by first parsing `#![never_type_options(...)]` via `find_attr!`, then falling back to edition defaults: Rust 2024 and later use `!`, older editions use `()`.

## Dependencies

`mod.rs` depends on:

- HIR data and attributes from `rustc_hir`, including body ids, item-local maps, spans, attributes, and diverging behavior enums.
- Type and inference infrastructure from `rustc_middle::ty` and `rustc_infer::infer`.
- Trait obligation infrastructure from `rustc_trait_selection::traits` and error-reporting `TypeErrCtxt`.
- HIR type lowering APIs from `rustc_hir_analysis::hir_ty_lowering`, especially `HirTyLowerer`, `InherentAssocCandidate`, and `RegionInferReason`.
- Session, diagnostics, and span types from `rustc_session`, `rustc_errors`, and `rustc_span`.
- Local crate types including `CoerceMany`, `CoroutineTypes`, `Diverges`, `EnclosingBreakables`, and `TypeckRootCtxt`.

## Integration Points

This file is the foundation for sibling modules in `fn_ctxt`. `checks.rs`, `inspect_obligations.rs`, `suggestions.rs`, `_impl.rs`, and `adjust_fulfillment_errors.rs` all extend or depend on `FnCtxt` and its root-context access. The `Deref` implementation makes APIs from `TypeckRootCtxt` available through `FnCtxt`, so many methods in sibling files access inference, typeck results, locals, and deferred checks through this context.

The `HirTyLowerer` implementation integrates function-body type checking with the shared HIR lowering pipeline. It allows body checking to lower user-written types while creating inference variables, recording user type annotations, registering required obligations, and using the current parameter environment.

`err_ctxt` integrates with trait-selection diagnostics by exposing in-progress typeck results, divergence fallback state, normalization behavior, and autoderef traces. `LoweredTy` is used by struct/path checking in `checks.rs` to keep both user-provided raw types and normalized forms available for annotations and obligations.

Never-type fallback configuration integrates with edition behavior and internal rustc attributes, then feeds later divergence/block checking and diagnostics through fields stored on `FnCtxt`.

## Risks

`FnCtxt` owns many mutable cells and refcells used across the body-checking pipeline. Borrowing order matters, especially around typeck results, enclosing breakables, locals, fulfillment context, and return coercion. Adding long-lived borrows in one module can break sibling code that expects short borrow scopes.

The `Deref` to `TypeckRootCtxt` is convenient but hides ownership boundaries. New code can accidentally mutate root-level shared state when only per-body state was intended.

`err_ctxt` normalizes function signatures speculatively. If its obligation evaluation or variable resolution behavior changes, diagnostics can become less precise or can accidentally depend on inference side effects.

`select_inherent_assoc_candidates` intentionally probes candidate impls and collects fulfillment errors without committing failed inference. Changes here risk accepting invalid inherent associated type candidates, rejecting valid ones, or reporting confusing downstream errors.

`record_ty` adds obligations for aliases before normalizing and writing types. Removing or changing these obligations can affect diagnostic span quality because these obligations are meant to shadow worse spans from more generic well-formedness checks.

Never-type fallback is edition-sensitive and attribute-sensitive. Changes to `default_fallback` or attribute parsing can affect both type inference and diagnostics across many tests.

## Test and Build Signals

Core signals include successful compiler type-check builds and UI tests around body type checking, HIR type lowering in function bodies, trait ascriptions, associated type paths, inherent associated type candidate selection, alias normalization, dyn compatibility diagnostics, return coercions, divergence, and never-type fallback.

Edition-specific tests are important for never-type fallback because Rust 2024 uses `!` while older editions default to `()`. Diagnostic tests should also cover `TypeErrCtxt` behavior, normalized function signatures, autoderef traces, and error spans for obligations registered while recording lowered types.
