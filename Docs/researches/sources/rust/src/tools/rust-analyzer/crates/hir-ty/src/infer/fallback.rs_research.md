# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/fallback.rs

## Purpose

This file implements type inference fallback for unresolved inference variables after normal obligation selection has made as much progress as possible. It defaults unconstrained integer variables to `i32`, floating variables to `f64`, and diverging type variables to either `()`, `!`, or a context-dependent choice. The behavior mirrors rustc compatibility concerns around never-type fallback and edition/feature gating.

## Important APIs and Data Structures

- `DivergingFallbackBehavior` models the three fallback policies: `ToUnit`, `ContextDependent`, and `ToNever`.
- `InferenceContext::type_inference_fallback` is the public orchestration point for fallback in this file.
- `fallback_types` collects unresolved variables, determines diverging fallback decisions, and applies fallbacks one variable at a time.
- `fallback_if_possible` maps unresolved int vars to `i32`, float vars to `f64`, and selected diverging vars to their calculated fallback type.
- `calculate_diverging_fallback` analyzes coercion and subtype flow among type variables to decide whether diverging variables should remain never-like or fall back to unit for compatibility.
- `create_coercion_graph` builds a `petgraph::Graph<(), ()>` whose nodes are inference variable roots and edges represent pending `Coerce` or `Subtype` predicates.

## Control Flow

`type_inference_fallback` logs pending obligations, asks the fulfillment context to select obligations where possible, then calls `fallback_types`. If fallback happened, it selects obligations again because newly unified fallback types may unblock opaque type inference or other pending obligations.

`fallback_types` queries unresolved inference variables from the inference context. If there are none, it returns immediately. Otherwise it chooses a diverging fallback behavior from the edition and feature flags: Rust 2024 always uses `!`, unstable `never_type_fallback` uses context-dependent behavior, and older default behavior uses `()`. It then computes a diverging fallback map and calls `fallback_if_possible` for each unresolved variable.

`calculate_diverging_fallback` builds a coercion graph from current obligations, extracts unsolved type variable IDs, and computes root variables known to originate from diverging coercions. It then marks roots reachable from diverging variables and roots reachable from non-diverging variables. In context-dependent mode, a diverging variable that can reach non-diverging code falls back to `()`; otherwise it falls back to `!`. In explicit modes, the chosen policy applies uniformly.

`create_coercion_graph` filters pending obligations down to no-bound-var `Coerce` and `Subtype` predicates, resolves both endpoints to root type variables, and adds graph edges from source to target. `root_vid` shallowly resolves a type and returns the root `TyVid` when it is still an unresolved type variable.

## Dependencies

This code depends on `petgraph` for reachability analysis, `rustc_hash` collections, `rustc_type_ir::TyVid`, and the next solver predicate kinds for coercion/subtyping obligations. It uses `InferenceContext` internals including the inference table, fulfillment context, diverging type variable tracking, type constructors for `i32`, `f64`, `()`, and `!`, feature flags, edition data, and equality-demand helpers.

## Integration Points

Fallback runs late in inference, after most constraints have been registered by expression, pattern, path, operator, and coercion inference. It consumes pending obligations from the fulfillment context and mutates inference state by equating unresolved variables with concrete fallback types. It also intentionally runs obligation selection both before and after fallback, which gives opaque type handling and trait selection another chance to resolve after defaults are installed.

## Risks

Never fallback is compatibility-sensitive. Incorrect graph construction or root resolution can cause `!` to leak into live code or preserve legacy `()` behavior where the newer edition expects `!`. Because the graph is built from pending obligations only, changes to obligation registration elsewhere can affect fallback without touching this file. The context-dependent branch intentionally omits some rustc relationship logic for unstable feature behavior, so parity with rustc is incomplete. Applying equality through `demand_eqtype_fixme_no_diag` also means fallback can create silent constraints whose diagnostics appear later or elsewhere.

## Test and Build Signals

Important test signals include inference tests for unconstrained integer and float literals, diverging expressions such as `return`, `panic!`, empty matches, `Some(return)`, branches mixing diverging and non-diverging expressions, Rust 2024 never fallback behavior, and the `never_type_fallback` feature. Build signals are successful `hir-ty` compilation and stable trait-solver obligation selection after fallback.
