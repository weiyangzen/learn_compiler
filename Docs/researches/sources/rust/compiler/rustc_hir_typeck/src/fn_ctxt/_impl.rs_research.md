# Research: sources/rust/compiler/rustc_hir_typeck/src/fn_ctxt/_impl.rs

## Purpose

`fn_ctxt/_impl.rs` is a broad implementation block for `FnCtxt`, providing the operational utilities used while type checking a function body. It records type-checking results, lowers HIR types and generic arguments, registers obligations, resolves paths and associated items, applies adjustments, reports common diagnostics, manages coroutine and breakable contexts, and resolves inference variables when local type information is required.

The file acts as glue between HIR lowering, inference, trait selection, diagnostics, and `TypeckResults` storage.

## Important APIs and Data Structures

- Result recording helpers: `write_ty()`, `write_field_index()`, `write_resolution()`, `write_method_call_and_enforce_effects()`, `write_user_type_annotation_from_args()`, `write_user_type_annotation()`, and private `write_args()`.
- Type lookup and lowering helpers: `local_ty()`, `node_ty()`, `node_ty_opt()`, `lower_ty()`, `lower_ty_saving_user_provided_ty()`, `lower_const_arg()`, `field_ty()`, and `user_args_for_adt()`.
- Inference and normalization helpers: `resolve_vars_with_obligations()`, `normalize()`, `try_structurally_resolve_const()`, `structurally_resolve_type()`, `type_must_be_known_at_this_point()`, and `structurally_resolve_const()`.
- Obligation helpers: `require_type_meets()`, `require_type_is_sized()`, `require_type_is_sized_deferred()`, `require_type_has_static_alignment()`, `register_bound()`, `register_wf_obligation()`, `add_wf_bounds()`, `add_required_obligations_for_hir()`, and `add_required_obligations_with_code()`.
- Path and method resolution helpers: `resolve_ty_and_res_fully_qualified_call()` and `instantiate_value_path()`.
- Adjustment and diagnostics helpers: `apply_adjustments()`, `warn_if_unreachable()`, `report_ambiguity_errors()`, `select_obligations_where_possible()`, `make_overloaded_place_return_type()`, `type_var_is_sized()`, `err_args()`, and `note_internal_mutation_in_method()`.
- Context helpers: `record_deferred_call_resolution()`, `remove_deferred_call_resolutions()`, `drain_stalled_coroutine_obligations()`, `get_fn_decl()`, `with_breakable_ctxt()`, `probe_instantiate_query_response()`, and `expr_in_place()`.

The main data structures manipulated here are `TypeckResults`, fulfillment obligations, `GenericArgsRef<'tcx>`, `LoweredTy<'tcx>`, `UserSelfTy<'tcx>`, `UserArgs<'tcx>`, `Adjustment<'tcx>`, `MethodCallee<'tcx>`, and the `FnCtxt` side tables for locals, deferred call resolution, diverging type variables, deferred sized obligations, and enclosing breakable contexts.

## Control Flow

Recording flow is usually one-way from HIR checking into `TypeckResults`. `write_ty()` stores the node type, preserves an existing error type if one is already present, emits a delayed bug for suspicious non-error overwrites, and taints the context when the written type references an emitted error. Resolution and generic arguments are recorded similarly by `write_resolution()` and `write_args()`.

Adjustment flow starts in `apply_adjustments()`. The method enforces context effects for overloaded deref adjustments, records `NeverToAny` targets in `diverging_type_vars`, composes compatible adjustment stacks, diagnoses incompatible composition with a delayed bug, and converts place derefs to mutable when an auto-borrow mutability requires it.

Lowering flow converts HIR types and const arguments through the local lowerer, immediately registering well-formedness obligations. User-visible type annotations are canonicalized before normalization so borrow checking can later enforce user-provided lifetime and projection information. `can_contain_user_lifetime_bounds()` is the filter for storing those annotations.

Obligation flow centers on `select_obligations_where_possible()` and `report_ambiguity_errors()`. Both collect fulfillment errors, call `adjust_fulfillment_errors_for_expr_obligation()` for better spans, and report through the error context. Required item predicates are instantiated and normalized in `add_required_obligations_with_code()` before being registered.

Path instantiation is the longest flow. `instantiate_value_path()` probes generic path segments, rejects prohibited generic arguments, handles const params, `Self` constructors, associated functions/constants, type aliases for variants, generic argument count errors, defaulted or inferred arguments, user type annotation storage, normalization, required obligation registration, item type instantiation, inherent impl self-type unification, and final storage of resolved args. `resolve_ty_and_res_fully_qualified_call()` separately lowers qself for type-relative paths, registers WF obligations, consults cached method resolutions, invokes method resolution, reports failures, and writes the result.

## Dependencies

The file depends on HIR definitions and traversal, `rustc_hir_analysis::hir_ty_lowering` for lowering generic args and checking generic counts, `rustc_infer` canonical query-response APIs, `rustc_middle::ty` types and adjustments, trait selection normalization and obligation APIs, diagnostics from `rustc_errors`, lints from `rustc_session::lint` and `rustc_lint::builtin`, and local modules `callee`, `errors`, `method`, and crate-level types such as `FnCtxt`, `Expectation`, `LoweredTy`, `BreakableCtxt`, and `Diverges`.

It assumes access to many `FnCtxt` internals: `typeck_results`, `fulfillment_cx`, `locals`, `deferred_call_resolutions`, `deferred_sized_obligations`, `trait_ascriptions`, `diverges`, `diverging_type_vars`, `enclosing_breakables`, `body_id`, `param_env`, and the inference context.

## Integration Points

This implementation is the integration point for most body type-checking subsystems. Expression and pattern checkers call its write helpers to populate `TypeckResults`. Coercion and adjustment code relies on `apply_adjustments()` to record MIR-visible adjustments and never-type fallback inputs. HIR type lowering uses `lower_ty()` and `lower_const_arg()` to bind syntax to type-system terms while adding WF obligations.

Trait selection integrates through `register_bound()`, `register_wf_obligation()`, `add_required_obligations_for_hir()`, and the fulfillment reporting methods. Method resolution and value path instantiation connect parser/resolution output (`Res`, `QPath`, path segments) to typed item references and stored generic args. Diagnostics integrate with unreachable-code linting, missing type annotation errors, method mutation notes, `Self` constructor lints/errors, and edition-specific trait missing-method behavior.

## Risks

The file contains many stateful side effects, so call ordering matters. User type annotations must be stored before normalization or inference unifications erase `_` and user lifetime information. `write_ty()` permits some diagnostic reprocessing but treats non-error overwrites as delayed bugs, so new callers must avoid duplicate writes unless they are diagnostic-only.

`apply_adjustments()` has narrow composition rules. Adding new adjustment combinations without updating composition can produce delayed bugs or invalid MIR. Its recording of `NeverToAny` variables feeds fallback behavior in `fallback.rs`, so removing or moving that side effect changes never-type fallback.

`instantiate_value_path()` combines many special cases: associated items, trait method legality, alias variant constructors, `Self` constructors from outer items, const params, and explicit late-bound generic arguments. Small changes can affect diagnostics, inferred generic arguments, user-provided type preservation, or visibility errors.

Inference resolution helpers intentionally report `E0282` only when variables remain unresolved after obligation selection. Calling them too early can over-constrain or prematurely error. `with_breakable_ctxt()` notes a FIXME about `swap_remove`, indicating context stack/index invariants need care.

## Test/Build Signals

Build signals include type checking against HIR lowering, trait selection, adjustment, diagnostics, and method-resolution APIs. Compiler tests should cover unreachable-code lint suppression for async/await and derived impls, user-provided type annotations with lifetimes/projections/inference, generic argument count errors, `Self` constructor legality and linting, fully qualified calls, associated const args including inherent type const transformation, and method resolution cache behavior.

Adjustment tests should cover `NeverToAny`, overloaded deref effect enforcement, reborrow replacement, mutable auto-borrow deref conversion, and invalid composition delayed bugs. Obligation tests should confirm span-adjusted fulfillment errors, ambiguity reporting, sized/static-alignment obligations, coroutine stalled obligation draining, and structural type/const resolution errors.
