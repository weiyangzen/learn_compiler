# Research: sources/rust/compiler/rustc_hir_typeck/src/typeck_root_ctxt.rs

## Purpose

`typeck_root_ctxt.rs` defines `TypeckRootCtxt`, the shared type-checking state for a typeck root and nested bodies such as closures. It owns the inference context, typeck result tables, local variable type table, trait fulfillment engine, deferred-check queues, opaque-type writeback guard state, and fallback-related diverging type variables.

The file is small but foundational. It creates the root inference context and provides obligation-registration helpers used throughout `rustc_hir_typeck`.

## Important APIs and Data Structures

- `TypeckRootCtxt<'tcx>` is the central structure. It stores:
  - `infcx: InferCtxt<'tcx>` for type inference in the root and nested bodies.
  - `typeck_results: RefCell<ty::TypeckResults<'tcx>>` for the output tables populated during typeck.
  - `locals: RefCell<HirIdMap<Ty<'tcx>>>` for local binding and parameter types.
  - `fulfillment_cx: RefCell<Box<dyn TraitEngine<'tcx, FulfillmentError<'tcx>>>>` for trait obligations.
  - `checked_opaque_types_storage_entries` to detect opaque uses added after opaque handling.
  - Deferred queues for sized obligations, call resolution, casts, transmutes, inline asm, repeat expressions, and diverging type variables.
- `impl Deref<Target = InferCtxt<'tcx>>` lets users of `TypeckRootCtxt` access inference-context methods directly.
- `TypeckRootCtxt::new` constructs the inference context for one body owner, initializes `TypeckResults`, creates the trait engine, and initializes all shared queues.
- `register_predicate` validates that an obligation has no escaping bound vars and registers it with the fulfillment engine.
- `register_predicates` registers an iterator of obligations.
- `register_infer_ok_obligations` registers obligations from an `InferOk<T>` and returns the contained value.

## Control Flow

`new` receives a `TyCtxt` and local definition id for the typeck root. It finds the HIR owner, creates an inference context configured for HIR typeck and the body's typing mode, initializes empty `TypeckResults` for that owner, constructs a trait engine bound to the inference context, and returns a root context with empty local/deferred state.

During type checking, modules register trait and well-formedness obligations through `register_predicate`, `register_predicates`, or `register_infer_ok_obligations`. The single-obligation helper checks for escaping bound variables before forwarding the obligation to the fulfillment engine. The `InferOk` helper is used after operations such as method lookup, deref lookup, or other inference queries that return a value plus obligations.

The structure's deferred queues are filled by other modules and drained later by the broader typeck pipeline. This file only defines and initializes those queues.

## Dependencies

The file depends on `rustc_infer` for `InferCtxt`, `InferOk`, opaque storage entry counters, and inference-context construction. It depends on `rustc_middle::ty` for `Ty`, `TyCtxt`, `TypeckResults`, `TyVid`, and `TypingMode`. It depends on `rustc_trait_selection::traits` for `TraitEngine`, `FulfillmentError`, and obligation registration.

HIR dependencies provide `LocalDefId`, `HirId`, and owner maps. Local module dependencies include `callee::DeferredCallResolution` and deferred check types from cast handling.

## Integration Points

`FnCtxt` instances for a root function and nested bodies share a `TypeckRootCtxt`. That sharing lets closures and their parent body use one inference context, one fulfillment engine, shared local type information where scoping allows it, and shared deferred work queues.

Most other files in `rustc_hir_typeck` rely on the obligation helpers here. Operator lookup, pattern checking, place operations, expression checking, coercions, casts, inline asm, and opaque type handling all eventually register obligations or write into `typeck_results` stored here.

`opaque_types.rs` uses `checked_opaque_types_storage_entries` to mark and validate the point after which new opaque uses should not appear. `fallback` uses `diverging_type_vars` to guide never-type fallback. Call checking uses `deferred_call_resolutions` for closure call resolution after upvar inference.

## Risks

Because this context is shared by nested bodies, changing ownership or initialization can affect closure inference, obligation fulfillment, and local-type visibility. Incorrectly separating or duplicating the fulfillment engine would change when obligations are solved and reported.

The `Deref` implementation is convenient but means many callers implicitly access `InferCtxt` methods through `TypeckRootCtxt`. Changes to the stored inference context or its typing mode can have broad effects that are not obvious from call sites.

The obligation guard against escaping bound variables catches invalid predicates early. Removing or weakening it can move failures into the trait solver or produce harder-to-diagnose ICEs.

Deferred queues rely on being initialized empty and shared for the whole root. Moving them to per-closure state or draining them at the wrong time can skip later validation for casts, asm, transmutes, repeat expressions, or deferred closure calls.

## Test and Build Signals

Useful signals include full `rustc_hir_typeck` compilation and tests involving nested closures, closure calls before upvar inference, deferred cast/transmute/asm/repeat checks, opaque type handling across writeback, and never-type fallback.

There are few direct tests for this file because it mostly stores shared state. Regression signals are usually ICEs, missing obligations, duplicated diagnostics, or changes in inference results in tests owned by expression, pattern, closure, cast, and opaque type checking.
