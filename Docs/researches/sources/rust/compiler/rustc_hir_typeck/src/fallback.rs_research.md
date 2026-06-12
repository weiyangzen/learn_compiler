# Research: sources/rust/compiler/rustc_hir_typeck/src/fallback.rs

## Purpose

`fallback.rs` implements `FnCtxt`'s final type-inference fallback pass. It resolves still-unconstrained inference variables after normal obligation selection has made as much progress as possible. Numeric variables get built-in defaults, float variables can use an `f32` compatibility fallback for `f32: From<{float}>`, and diverging type variables can fall back to `()` or `!` according to `DivergingFallbackBehavior`.

The file also owns diagnostics related to never-type fallback migration: linting code that depends on unit fallback, linting unsafe operations affected by never fallback, and generating targeted annotation suggestions.

## Important APIs and Data Structures

- `FnCtxt::type_inference_fallback()` is the entry point. It runs pending obligation selection, calls fallback, then retries obligation selection if fallback changed any type.
- `fallback_types()` gathers unresolved variables, computes diverging fallback and `f32` fallback sets, then applies `fallback_if_possible()` to each unresolved type.
- `fallback_if_possible()` chooses the concrete fallback: error type if the context is tainted, `i32` for unconstrained ints, `f32` or `f64` for floats, or the configured diverging fallback type for variables in the diverging set.
- `calculate_fallback_to_f32()` identifies unresolved float variables whose root variable appears in `from_float_for_f32_root_vids()` and emits `FLOAT_LITERAL_F32_FALLBACK`.
- `calculate_diverging_fallback()` computes diverging type variables, builds a coercion/subtyping graph, emits never-fallback lints, and returns the unresolved type variables eligible for diverging fallback.
- `create_coercion_graph()` builds a `VecGraph<ty::TyVid, true>` from pending `Coerce` and `Subtype` predicates.
- `AnnotateUnitFallbackVisitor` walks HIR to suggest explicit `()` annotations, local type annotations, turbofish arguments, or trait method qself syntax.
- `UnsafeUseReason` and `compute_unsafe_infer_vars()` classify inference variables that flow into unsafe calls, methods, paths, raw derefs, and union fields.

Important data structures include `UnordSet<Ty<'tcx>>` for diverging fallback variables, `UnordSet<FloatVid>` for `f32` fallback variables, `UnordMap<ty::TyVid, (HirId, Span, UnsafeUseReason)>` for unsafe inference-variable uses, and the coercion graph used to propagate flow relationships among type variables.

## Control Flow

The normal path begins in `type_inference_fallback()`. It first invokes `select_obligations_where_possible()` so pending trait and normalization obligations can constrain variables before fallback is attempted. If unresolved variables remain, `fallback_types()` computes two preconditions: which diverging type variables should fall back and which float variables should prefer `f32`.

`calculate_diverging_fallback()` exits early when the crate behavior is `NoFallback`; otherwise it chooses either unit or never as the fallback type. It then gathers root variables from `diverging_type_vars`, compares them to unresolved type variables, and records the unresolved variables whose roots are diverging. Before returning, it probes whether switching from unit to never would introduce obligation errors, emits `DEPENDENCY_ON_UNIT_NEVER_TYPE_FALLBACK` when applicable, and checks whether related variables reach unsafe operations for `NEVER_TYPE_FALLBACK_FLOWING_INTO_UNSAFE`.

`fallback_if_possible()` applies concrete defaults without shallow-resolving the input type first. That is deliberate: the fallback decision is based on the original inference variable kind, while equality is later demanded against the selected fallback type so conflicts still surface as type errors. If any fallback occurs, `type_inference_fallback()` retries obligation selection because new concrete types can unblock previously stalled obligations.

Suggestion flow is HIR-driven. For each diverging vid, `try_to_suggest_annotations()` computes all graph-reachable vids and runs `AnnotateUnitFallbackVisitor` over the body. The visitor stops at the first useful annotation point, preferring `_` type holes, missing local type annotations, turbofish positions, method generic arguments, or trait method paths that can constrain a reachable vid to `()`.

## Dependencies

This file depends on `FnCtxt` state such as `fulfillment_cx`, `diverging_type_vars`, `typeck_results`, `body_id`, `param_env`, and `diverging_fallback_has_occurred`. It uses rustc HIR visitors, `TyCtxt`, inference variable roots, graph traversal utilities, trait fulfillment probing through `ObligationCtxt`, and lint/error definitions from `rustc_session::lint`, `rustc_lint::builtin`, and `crate::errors`.

External APIs used here include `pending_obligations()`, `try_evaluate_obligations()`, `root_var()`, `root_float_var()`, `shallow_resolve()`, `type_var_origin()`, HIR body lookup, typeck result queries for qpath resolutions and node args, and span suggestion capability checks.

## Integration Points

`apply_adjustments()` in `fn_ctxt/_impl.rs` records `NeverToAny` adjustment targets in `diverging_type_vars`; this file later consumes those variables. `select_obligations_where_possible()` is called before and after fallback to integrate fallback with the fulfillment engine. Diagnostic integration goes through `adjust_fulfillment_error_for_expr_obligation()` when probing never fallback migration breakage, so obligation spans can be refined before lint emission.

The lint output ties into rustc's edition and feature migration story: unit fallback compatibility, unsafe-code fallout from never fallback, and `f32` fallback compatibility for unsuffixed float literals used with `Into<f32>` or `From` obligations.

## Risks

Fallback is order-sensitive and diagnostic-sensitive. The implementation intentionally avoids resolving the variable before deciding its fallback kind; changing that could hide conflicts or change which default is selected. The coercion graph is built from only pending `Coerce` and `Subtype` predicates, so missing or differently shaped obligations could affect never-type diagnostics.

The `f32` fallback path can be expensive under the new solver, which is why the code short-circuits when no unresolved float variables exist and when no `f32: From<{float}>` roots are found. Removing those guards could regress compile time.

The unsafe-flow lint relies on graph reachability and a HIR scan of unsafe operations. False positives or missed roots could affect migration warnings around unsafe calls, raw pointer derefs, and union fields. Annotation suggestions are intentionally best-effort and stop at one point per diverging vid, so span validity and macro hygiene checks are important.

## Test/Build Signals

Build signals include successful compilation of this module against `rustc_hir`, `rustc_middle`, `rustc_trait_selection`, graph utilities, and lint/error types. Runtime/compiler-test signals should cover unsuffixed integer and float fallback, `f32: From<{float}>` fallback linting, tainted-by-error fallback to error types, diverging fallback to `()` and `!`, and `NoFallback` behavior.

Diagnostic tests should exercise `DEPENDENCY_ON_UNIT_NEVER_TYPE_FALLBACK`, `NEVER_TYPE_FALLBACK_FLOWING_INTO_UNSAFE`, and annotation suggestions for `_`, locals, turbofish, method calls, and trait method paths. Performance-sensitive tests should include many pending obligations with no float variables to validate the `calculate_fallback_to_f32()` short-circuit.
